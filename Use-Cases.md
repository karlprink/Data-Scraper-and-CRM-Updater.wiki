### Use Case 1: Auto-fill Company Data

| | |
| :--- | :--- |
| **Actor:** | Collaboration manager |
| **Goal:** | To automatically populate a company's Notion page with the latest official data and a valid website URL. |
| **Related user stories**: | US1-US5, US7|
| **Trigger:** | Clicks "Auto-fill" link. |
| **Preconditions:** | 1. The collaboration manager is on a company page in Notion.<br>|
| **Main Success Flow:** |-> 1. User fills the `Registrikood` (Business Register Code) field on the page. <br>-> 2. Manager clicks "Auto-fill".<br><- 3. System reads the `Registrikood`.<br><- 4. System finds the company in the Business Register CSV.<br><- 5. System populates the company's Notion fields (Name, Address, `Põhitegevus`, etc.).<br><- 6. System reads the EMTAK code, looks up the broad category from its internal dictionary, and populates the `Tegevusvaldkond` field.<br><- 7. System sees the `Veebileht` field is empty and calls the Google Search API.<br><- 8. System filters search results (skipping registers like `teatmik.ee`) and populates `Veebileht` with the first valid URL.<br><- 9. The Notion page reflects the newly populated data. |
| **Postcondition:** | The company's Notion page fields (Name, Address, `Põhitegevus`, `Tegevusvaldkond`, `Veebileht`) are populated with the correct data. |
| **Alternate Scenarios:** | **1a. Invalid or Missing Register Code **<br>   -> 1. The `Registrikood` field is empty or contains a code that does not exist in the CSV.<br>   <- 2. System searches the CSV and fails to find a match.<br>   <- 3. The function stops. No fields are populated.<br>   **Postcondition:** No fields on the Notion page are changed. The page remains as it was.<br><br>**1b. Website Not Found **<br>   -> 1. System successfully populates all data from the CSV (Main Flow steps 1-5).<br>   <- 2. The Google Search API is called but returns no relevant results (or all are filtered out).<br>   <- 3. The function completes. All fields *except* `Veebileht` are populated.<br>   **Postcondition:** The Notion page fields are populated with data from the CSV, but the `Veebileht` field remains empty.<br><br>**1c. Vercel Function Timeout**<br>   -> 1. System begins parsing the large CSV file.<br>   <- 2. The operation takes longer than the Vercel function's maximum execution time (e.g., 10 seconds) and the function times out.<br>   <- 3. No data is populated, and the user sees no change.<br>   **Postcondition:** No fields on the Notion page are changed. The page remains as it was. |

---

### Use Case 2: Populate Staff Contacts via AI Scraper

| | |
| :--- | :--- |
| **Actor:** | Collaboration manager |
| **Goal:** | To automatically scrape a company's website for key staff and add them to the CRM as linked contacts. |
| **Related user stories** | US9-US11, US13-US14 |
| **Trigger:** | Clicks "Update Staff" link. |
| **Preconditions:** | 1. "Companies" and "Contacts" databases exist and can be linked via a Notion Relation.<br>2. The collaboration manager is on a company page. |
| **Main Success Flow:** | -> 1. Manager clicks "Update Staff".<br><- 2. System reads the `Veebileht` URL from the company's Notion page.<br><- 3. System sends the website URL to the Gemini API with a prompt to find staff (name, role, email) and return them as JSON.<br><- 4. Gemini API returns a JSON array of found contacts (e.g., `[{"name": "Mari Maasikas", "role": "CEO", "email": "mari@firma.ee", "phone number": "+372 55523626"}]`).<br><- 5. System iterates the JSON array.<br><- 6. For each contact, the system creates a new page in the "Contacts" database, populating their Name, Role, Phone Number and Email.<br><- 7. System sets the "Company" relation field on the new contact page, linking it back to the company.<br><- 8. The company's page in Notion updates to show the new contacts in its relation field. |
| **Postcondition:** | New pages for each found staff member exist in the "Contacts" database. Each new contact page is correctly linked via the Relation property back to the original company page. |
| **Alternate Scenarios:** | **2a. Missing Website **<br>   -> 1. The `Veebileht` field on the company page is empty.<br>   -> 2. Manager clicks "Update Staff".<br>   <- 3. The Vercel function (or the formula in the link) detects there is no URL to process and stops immediately.<br>   <- 4. No API call is made and no contacts are added.<br>   **Postcondition:** No API call is made. No new contact pages are created. The database state is unchanged.<br><br>**2b. No Contacts Found on Page **<br>   -> 1. System sends the `Veebileht` URL to the Gemini API (Main Flow steps 1-3).<br>   <- 2. The Gemini API correctly finds no staff data and returns an **empty JSON array `[]`**.<br>   <- 3. The system receives the empty array and creates no new pages.<br>   <- 4. The function completes successfully.<br>   **Postcondition:** No new contact pages are created. The function completes without error. The database state is unchanged.<br><br>**2c. AI API Failure**<br>   -> 1. System sends the `Veebileht` URL to the Gemini API.<br>   <- 2. The Gemini API returns an error (e.g., 500 error, API key invalid, quota exceeded, or timeout).<br>   <- 3. The function logs the error and stops.<br>   <- 4. No contacts are added.<br>   **Postcondition:** No new contact pages are created. An error is logged. The database state is unchanged. |

### Use Case 3: Re-run Autofill on an Existing Company

| | |
| :--- | :--- |
| **Actor:** | Collaboration manager |
| **Goal:** | To refresh a company's official data from the register without losing manually entered custom data. |
| **Related user stories:** | US1-US5, US7 |
| **Trigger:** | Clicks "Auto-fill" link on a previously populated page. |
| **Preconditions:** | 1. The collaboration manager is on a company page that was previously auto-filled.<br>2. The manager may have manually added data to other fields.<br>3. The `Registrikood` field is still correct. |
| **Main Success Flow:** | -> 1. Manager clicks "Auto-fill" (for a second time).<br><- 2. System reads the `Registrikood`.<br><- 3. System finds the company's *latest* data in the Business Register CSV.<br><- 4. System **overwrites** all fields it manages (Name, Address, `Põhitegevus`, etc.) with the new data.<br><- 5. System **preserves** all data in fields it does not manage.<br><- 6. System re-runs the `Tegevusvaldkond` mapping (in case the code changed).<br><- 7. System re-runs the Google Search logic *only if* the `Veebileht` field is still empty. |
| **Postcondition:** | The company's Notion page fields are updated with the freshest data from the CSV, while all manually-entered data in other fields is preserved. |
| **Alternate Scenarios:** | **7a. Company No Longer in Register**<br>   -> 1. Manager clicks "Auto-fill".<br>   <- 2. System searches the CSV for the `Registrikood` (e.g., the company went bankrupt and was removed).<br>   <- 3. System fails to find a match.<br>   <- 4. The function stops. **No fields are overwritten or cleared.**<br>   **Postcondition:** The page remains in its last known state. No data is changed or deleted. |

---

### Use Case 4: Update Staff (Duplicate Handling)

| | |
| :--- | :--- |
| **Actor:** | Collaboration manager |
| **Goal:** | To refresh a company's staff list, adding new members and updating existing ones without creating duplicates. |
| **Related user stories:** | US9-US11, US13-US14 |
| **Trigger:** | Clicks "Update Staff" link on a page with existing contacts. |
| **Preconditions:** | 1. The company page already has one or more contacts linked from a previous run.<br>2. The `Veebileht` field has a valid URL. |
| **Main Success Flow:** | -> 1. Manager clicks "Update Staff".<br><- 2. System fetches the new staff list from the Gemini API (as JSON).<br><- 3. System gets a list of *existing* contacts already linked to this company (via Notion API).<br><- 4. System iterates the new JSON list. For each person (e.g., "Mari Maasikas"):<br>   <- 5. System checks if "Mari Maasikas" (or her email) is in the *existing* contact list.<br>   <- 6. **(If Match Found):** System updates Mari's existing Notion page (e.g., if her Role changed from "Manager" to "CEO").<br>   <- 7. **(If No Match Found):** System creates a new contact page for this person and links it to the company (as in UC 2). |
| **Postcondition (Main):** | The company's staff list is updated. New staff are added as new pages, existing staff are modified, and no duplicate contact pages are created. |
| **Alternate Scenarios:** | **8a. Staff Member Removed from Website**<br>   -> 1. A staff member (e.g., "Peeter Kask") who existed in the "Contacts" DB is *no longer* listed on the website.<br>   <- 2. System gets the new JSON list, which does not include "Peeter Kask".<br>   <- 3. The system's logic (in Main Flow) only adds or updates; it does not perform deletions.<br>   **Postcondition:** The "Peeter Kask" contact page remains in the "Contacts" database and is still linked to the company. (This is expected behavior, as the system cannot confirm if the person was fired or just removed from the page). |

### Use Case 5: Refresh Business Register Data 

| | |
| :--- | :--- |
| **Actor:** | **System** (triggered by Collaboration Manager) |
| **Goal:** | To ensure the system uses relatively fresh data (max 24h old) while minimizing slow external downloads. |
| **Related user stories:** | US2 |
| **Trigger:** | User clicks "Auto-fill" or manually requests a data refresh. |
| **Preconditions:** | The external Estonian Business Register URL is accessible. |
| **Main Flow:** | -> 1. **System** receives a request to access company data.<br><- 2. **System** checks the local storage/cache for the `ariregister_data.csv` file.<br><- 3. **System** checks the "Last Modified" timestamp of the file.<br><- 4. **Decision Point:**<br>    * **A (Cache Hit):** If the file exists AND is younger than 24 hours, the System **skips the download** and loads the local file.<br>    * **B (Cache Miss):** If the file is missing OR older than 24 hours, the System **downloads the fresh CSV** from the external URL.<br><- 5. **(If Downloaded):** System overwrites the local cache file with the new data.<br><- 6. **(If Downloaded):** System logs the update event with a timestamp: `Cache Miss: Data downloaded at [TIME]`. |
| **Postcondition:** | The system proceeds with the autofill process using valid data. |
| **Alternate Scenarios:** | **5a. Download Failed**<br> -> 1. Cache is expired (older than 24h).<br> <- 2. System attempts to download fresh data but fails (External API down / Timeout).<br> <- 3. **System fallback:** System uses the *existing* (older) cache file to prevent a total crash, but logs a warning: `Download failed. Using stale data.` |

---

### Use Case 6: Manage System Configuration

| | |
| :--- | :--- |
| **Actor:** | **Collaboration Manager** |
| **Goal:** | To view status or update API keys (Gemini, Google) via Notion without needing developer access to Vercel. |
| **Related user stories:** | US7 (System control) |
| **Trigger:** | User opens the private "App Configuration" database in Notion. |
| **Preconditions:** | A dedicated "App Configuration" database exists in Notion and is shared with the integration. |
| **Main Flow:** | -> 1. **Collaboration Manager** notices an API key has expired or wants to rotate keys.<br>-> 2. **Manager** opens the "App Configuration" database in Notion.<br>-> 3. **Manager** edits the "Value" property of the `GEMINI_API_KEY` row.<br><- 4. (Next time Autofill/Update Staff runs): **System** fetches configuration from this Notion table instead of static environment variables.<br><- 5. **System** uses the new key for the operation. |
| **Postcondition:** | The system uses the updated credentials immediately for all future requests. |
| **Alternate Scenarios:** | **6a. User Deletes a Key**<br> -> 1. Manager accidentally deletes the `GEMINI_API_KEY` row from Notion.<br> -> 2. Manager tries to run "Update Staff".<br> <- 3. System attempts to read the key, finds it missing.<br> <- 4. System returns a user-friendly error: "Configuration Error: GEMINI_API_KEY missing from Config Database." |

---

### Use Case 6: Manage System Configuration via Notion

| | |
| :--- | :--- |
| **Actor:** | **Collaboration Manager** |
| **Goal:** | To update system API keys (Gemini, Google) instantly via a visual dashboard in Notion, without needing developer access or re-deployments. |
| **Related user stories:** | US18 |
| **Trigger:** | Manager edits a row in the "App Configuration" Notion database. |
| **Preconditions:** | 1. A dedicated "App Configuration" database exists in Notion.<br>2. The Vercel project is configured with the "Bootstrap" environment variables (`NOTION_SECRET`, `CONFIG_DATABASE_ID`). |
| **Main Flow:** | -> 1. **Collaboration Manager** navigates to the "Settings / Configuration" page in Notion.<br>-> 2. **Manager** opens the card for the key they want to update (e.g., "Gemini API Key").<br>-> 3. **Manager** pastes the new secret into the "Value" property field.<br>-> 4. **Manager** triggers a functional workflow (e.g., clicks "Update Staff").<br><- 5. **System** uses the bootstrap `NOTION_SECRET` to connect to Notion.<br><- 6. **System** queries the "App Configuration" database.<br><- 7. **System** dynamically retrieves the new `GEMINI_API_KEY` value provided by the manager.<br><- 8. **System** initializes the AI client with this new key and executes the task.<br><- 9. **System** completes the task successfully. |
| **Postcondition:** | The system successfully executes using the new credentials immediately after the user updates them. |
| **Alternate Scenarios:** | **6a. Configuration Key Missing**<br> -> 1. Manager accidentally deletes the `GEMINI_API_KEY` row or leaves the "Value" empty.<br> -> 2. Manager triggers "Update Staff".<br> <- 3. System queries the config database but cannot find the required key.<br> <- 4. System halts execution.<br> <- 5. System returns a descriptive error: "Configuration Error: 'GEMINI_API_KEY' not found in App Configuration." |


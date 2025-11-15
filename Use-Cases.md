### Use Case 1: Auto-fill Company Data

| | |
| :--- | :--- |
| **Actor:** | Collaboration manager |
| **Goal:** | To automatically populate a company's Notion page with the latest official data and a valid website URL. |
| **Related user stories**: | US1-US5, US7|
| **Trigger:** | Clicks "Auto-fill" link. |
| **Preconditions:** | 1. The collaboration manager is on a company page in Notion.<br>2. The `Registrikood` (Business Register Code) field on that page is filled. |
| **Main Success Flow:** | -> 1. Manager clicks "Auto-fill".<br><- 2. System reads the `Registrikood`.<br><- 3. System finds the company in the Business Register CSV.<br><- 4. System populates the company's Notion fields (Name, Address, `Põhitegevus`, etc.).<br><- 5. System reads the EMTAK code, looks up the broad category from its internal dictionary, and populates the `Tegevusvaldkond` field.<br><- 6. System sees the `Veebileht` field is empty and calls the Google Search API.<br><- 7. System filters search results (skipping registers like `teatmik.ee`) and populates `Veebileht` with the first valid URL.<br><- 8. The Notion page reflects the newly populated data. |
| **Postcondition:** | The company's Notion page fields (Name, Address, `Põhitegevus`, `Tegevusvaldkond`, `Veebileht`) are populated with the correct data. |
| **Alternate Scenarios:** | **1a. Invalid or Missing Register Code (UC 5)**<br>   -> 1. The `Registrikood` field is empty or contains a code that does not exist in the CSV.<br>   <- 2. System searches the CSV and fails to find a match.<br>   <- 3. The function stops. No fields are populated.<br>   **Postcondition:** No fields on the Notion page are changed. The page remains as it was.<br><br>**1b. Website Not Found (UC 6)**<br>   -> 1. System successfully populates all data from the CSV (Main Flow steps 1-5).<br>   <- 2. The Google Search API is called but returns no relevant results (or all are filtered out).<br>   <- 3. The function completes. All fields *except* `Veebileht` are populated.<br>   **Postcondition:** The Notion page fields are populated with data from the CSV, but the `Veebileht` field remains empty.<br><br>**1c. Vercel Function Timeout**<br>   -> 1. System begins parsing the large CSV file.<br>   <- 2. The operation takes longer than the Vercel function's maximum execution time (e.g., 10 seconds) and the function times out.<br>   <- 3. No data is populated, and the user sees no change.<br>   **Postcondition:** No fields on the Notion page are changed. The page remains as it was. |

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
| **Alternate Scenarios:** | **2a. Missing Website (UC 7)**<br>   -> 1. The `Veebileht` field on the company page is empty.<br>   -> 2. Manager clicks "Update Staff".<br>   <- 3. The Vercel function (or the formula in the link) detects there is no URL to process and stops immediately.<br>   <- 4. No API call is made and no contacts are added.<br>   **Postcondition:** No API call is made. No new contact pages are created. The database state is unchanged.<br><br>**2b. No Contacts Found on Page (UC 8)**<br>   -> 1. System sends the `Veebileht` URL to the Gemini API (Main Flow steps 1-3).<br>   <- 2. The Gemini API correctly finds no staff data and returns an **empty JSON array `[]`**.<br>   <- 3. The system receives the empty array and creates no new pages.<br>   <- 4. The function completes successfully.<br>   **Postcondition:** No new contact pages are created. The function completes without error. The database state is unchanged.<br><br>**2c. AI API Failure**<br>   -> 1. System sends the `Veebileht` URL to the Gemini API.<br>   <- 2. The Gemini API returns an error (e.g., 500 error, API key invalid, quota exceeded, or timeout).<br>   <- 3. The function logs the error and stops.<br>   <- 4. No contacts are added.<br>   **Postcondition:** No new contact pages are created. An error is logged. The database state is unchanged. |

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

### Use Case 5: Handle Invalid or Missing Register Code

| | |
| :--- | :--- |
| **Actor:** | Collaboration manager |
| **Goal:** | To be clearly informed that the autofill cannot proceed due to bad input. |
| **Related user stories:** | US6, US8 |
| **Trigger:** | Clicks "Auto-fill" link. |
| **Preconditions:** | 1. The `Registrikood` field is **empty** OR contains a code that **does not exist** in the CSV. |
| **Main Flow:** | -> 1. Manager clicks "Auto-fill".<br><- 2. System reads the `Registrikood`.<br><- 3. System searches the CSV and fails to find a match.<br><- 4. The function stops (fails gracefully). |
| **Postcondition:** | No fields are populated. The page remains as it was. |
| **Alternate Scenarios:** | **3a. Vercel Function Timeout**<br>   -> 1. Manager clicks "Auto-fill".<br>   <- 2. System reads the `Registrikood`.<br>   <- 3. The function begins searching the (very large) CSV and the process times out.<br>   <- 4. No change is made. The user is unaware if the code was invalid or if the system failed. |

---

### Use Case 6: Handle Missing Website (Autofill Scenario)

| | |
| :--- | :--- |
| **Actor:** | Collaboration manager |
| **Goal:** | To get all *other* company data even if a website cannot be found. |
| **Related user stories:** | US16, US17 |
| **Trigger:** | Clicks "Auto-fill" link. |
| **Preconditions:** | 1. The `Registrikood` is **valid**.<br>2. The Google Search API **fails** to return any valid URLs. |
| **Main Flow:** | -> 1. Manager clicks "Auto-fill".<br><- 2. System successfully populates all data from the CSV and maps the `Tegevusvaldkond`.<br><- 3. System calls Google Search API, but no results are found (or all are filtered out).<br><- 4. The function completes successfully. |
| **Postcondition:** | The Notion page is populated with all data *except* for the `Veebileht` field, which remains empty. |
| **Alternate Scenarios:** | **4a. Google Search API Failure**<br>   -> 1. System successfully populates all data from the CSV.<br>   <- 2. System attempts to call Google Search API.<br>   <- 3. The API call returns an error (e.g., quota exceeded, invalid API key).<br>   <- 4. The function logs the error and stops. The `Veebileht` field is left empty. |

---

### Use Case 7: Handle Missing Website (Staff Scrape Scenario)

| | |
| :--- | :--- |
| **Actor:** | Collaboration manager |
| **Goal:** | To be prevented from running a staff scrape that will obviously fail. |
| **Related user stories:** | US12 |
| **Trigger:** | Clicks "Update Staff" link. |
| **Preconditions:** | 1. The `Veebileht` field on the company page is **empty**. |
| **Main Flow:** | -> 1. Manager clicks "Update Staff".<br><- 2. The Vercel function (or the formula in the link itself) detects there is no URL to process.<br><- 3. The function stops immediately (or the link is disabled/invalid). |
| **Postcondition:** | No API call is made. No contacts are added. |
| **Alternate Scenarios:** | **5a. Link is Clicked Anyway**<br>   -> 1. The `Veebileht` field is empty, but the link is still active and clicked.<br>   <- 2. The Vercel function receives the request but gets an "empty" URL parameter.<br>   <- 3. The function logs this error and returns immediately, failing gracefully.<br>   <- 4. No API call is made. |

---

### Use Case 8: Handle No Staff Found on Website

| | |
| :--- | :--- |
| **Actor:** | Collaboration manager |
| **Goal:** | To run the staff update and get a clear "no result" rather than an error. |
| **Related user stories:** | US15 |
| **Trigger:** | Clicks "Update Staff" link. |
| **Preconditions:** | 1. The `Veebileht` field has a **valid URL**.<br>2. The website **does not list** any staff contacts, or the AI cannot find them. |
| **Main Flow:** | -> 1. Manager clicks "Update Staff".<br><- 2. System sends the `Veebileht` URL to the Gemini API.<br><- 3. Gemini API correctly determines no staff are listed and returns an **empty JSON array `[]`**.<br><- 4. The system receives the empty array and logs that no contacts were found.<br><- 5. The function completes successfully. |
| **Postcondition:** | No new contacts are created, and the system does not crash. |
| **Alternate Scenarios:** | **6a. AI API Failure**<br>   -> 1. System sends the `Veebileht` URL to the Gemini API.<br>   <- 2. The Gemini API returns an error (e.g., 500 error, API key invalid, quota exceeded).<br>   <- 3. The function logs the error and stops.<br>   <- 4. No contacts are added. |

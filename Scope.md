# Scope: Data-Scraper-and-CRM-Updater

## Iteration 1: Requirements Engineering & Prototyping  
**Duration:** 2 weeks  
**Effort:** 80 person hours  

### Goal  
The goal of this iteration is to gather, refine, and document all necessary functional and non-functional requirements for the Notion CRM Data-Scraper-and-Updater plugin.  

### Activities  
- **Requirement Elicitation:**  
  - Conduct interviews and workshops with stakeholders (collaboration managers) to gather functional requirements.  
  - Identify any technical or legal constraints (e.g., data privacy, terms of service for Äriregister and Teatmik.ee, Notion API rate limits).  

- **Documenting Functional Requirements:**  
  - Document as user stories the functional requirements for the two core features:  
    1. Autofill Single Company Profile  
    2. Batch Update Company Profiles  
  - Group these user stories into separate tables.  

- **Non-Functional Requirements:**  
  - Document performance (e.g., how long a batch update should take), security, and usability requirements.  
  - Define availability and scalability requirements for the data sources and Notion API.  

- **Scope and Prioritization:**  
  - Prioritize the user stories based on importance and technical feasibility.  
  - Finalize the scope of features to be implemented in subsequent development iterations.  

### Deliverables  
- Product Vision  
- Prioritized list of User Stories  
- Two detailed Use Cases  
- List of Non-Functional Requirements  
- First version of the Project Plan  
- A configured Version Control System with a project structure  
- A structured Wiki with all required documentation  
- A configured Issue Tracker with detailed tasks for Iteration 2  


---

## Iteration 2: Implementation of Core Autofill Feature  
**Duration:** 3 weeks  
**Effort:** 120 person hours  

### Goal  
The main goal of this iteration is to implement and test the core end-to-end functionality for autofilling a single company's profile using its Business Registry Code.  

### User Stories to Implement  
- **Autofill Company Profile:**  
  As a collaboration manager, I want to automatically populate a company's profile by submitting its Business Registry Code, so that I can save time and reduce manual data entry errors.  

- **Handle Input Errors:**  
  As a collaboration manager, I want to be notified immediately if a Business Registry Code is invalid or can't be found, so that I can correct the code without wasting time.  

### Tasks  
- Implement the backend web scraping logic to fetch data from the Estonian Business Register.  
- Implement the Notion API integration to populate properties on the target Notion page.  
- Implement validation for the submitted Business Registry Code.  
- Develop and integrate UI feedback notifications (success, error).  

### Testing  
- Conduct manual integration testing for the complete autofill workflow, from UI submission to successful Notion page update.  

### Deliverables  
- A functional and deployed "Autofill Single Company" feature.  
- The backend service capable of scraping and processing data from the Business Register.  
- The frontend integrations for initiating the autofill.  
- Unit and integration test reports.  


---

## Iteration 3: Implement AI Staff Scraper & Enhance Autofill
**Duration:** 3 weeks
**Effort:** 200 person hours

### Goal
The goal of this iteration is to **implement the new "Update Staff" feature**, which uses the Gemini AI to scrape websites and populate a separate "Contacts" database. This iteration also includes **enhancing the Iteration 2 "Autofill" feature** with Google Search for website finding and EMTAK mapping for categorization.

### User Stories / Use Cases to Implement

* **Enhance Autofill (Website):**
    * As a collaboration manager, I want the system to automatically find a company's website using Google Search if it's missing from the register so that we have website info present in the CRM
    * As a collaboration manager, I want the Google Search to be smart enough to skip results from data registers (like Teatmik.ee), so I get the real company homepage
* **Enhance Autofill (Category):**
    * As a collaboration manager, I want the system to automatically assign a field of activity for a company based on its data, so that I can organize and filter my CRM more efficiently.
* **Implement AI Staff Scraper:**
    * As a collaboration manager, I want to access all of the related staff members directly on a company's Notion page, so that I can quickly identify key contacts.
    * As a collaboration manager, I want to initiate the contact info update from a company's page (seperate button), so that I do not have to navigate to somewhere else (eg. contacts database)
    * As a collaboration manager, I want to automatically extract key staff contacts (like name, role, phone number and email) from a company's website, so that I have the most up-to-date information for outreach without having to manually search the page.
    * As a collaboration manager, I want the update process to stop and notify me if company's website is unavailable, so that I know the process failed and can try again later.
    * As a collaboration manager, I want the system to save new staff contacts into a separate "Contacts" database, so the company's main page isn't overcrowded.
    * As a collaboration manager, I want new contacts in the "Contacts" database to be automatically linked via a Relation to the correct company page so that it does not have to be done manually in notion GUI.
    * As a collaboration manager, I want the system to return "No data found" message and not fill any of the fields if the AI cannot find any staff info on the website.

### Tasks

* **Database Setup:**
    * Create the new "Contacts" database in Notion.
    * Establish a **Notion Relation** between the "Companies" database and the "Contacts" database. 
* **Autofill (`/api/autofill`) Enhancements:**
    * Integrate the **Google Custom Search JSON API** to find missing `Veebileht` URLs.
    * Implement filtering logic to ignore common register sites (`ariregister.rik.ee`, `teatmik.ee`).
    * Create the static **EMTAK dictionary (map)** for mapping 2-digit codes to `Tegevusvaldkond` names.
    * Update the `/api/autofill` function to use this dictionary.
* **Staff Scraper (`/api/update-staff`) Implementation:**
    * Create a **new Vercel function** (`/api/update-staff`).
    * Integrate the **Gemini API** for AI-powered data extraction.
    * Develop a robust prompt to send to Gemini, instructing it to return staff data in a clean JSON format.
    * Implement the Notion API logic to:
        1.  Parse the JSON response from Gemini.
        2.  Create new pages in the "Contacts" database.
        3.  **Programmatically set the Relation field** to link the new contact to the correct company.
* **Notion Template Update:**
    * Add a new "Update Staff" (or "Uuenda kontakte") link/button to the "Companies" database template to trigger the new Vercel function.

### Testing
* Conduct testing on the enhanced "Autofill" to ensure the EMTAK mapping and website-finding work correctly.
* Conduct end-to-end testing on the "Update Staff" workflow:
    * Test with a website that has clear staff data (Success: contacts are created and linked).
    * Test with a website that has *no* staff data (Success: no contacts are created, no error occurs).
    * Test with a failed API call (Success: no contacts are created, error is logged).

### Deliverables
* An **enhanced `/api/autofill` function** that now populates `Veebileht` and `Tegevusvaldkond`.
* A new, functional **`/api/update-staff` function** that uses the Gemini AI.
* A new, populated **"Contacts" database** in Notion, correctly related to the "Companies" database.
* An updated "Companies" database template with the new "Update Staff" trigger.

--- 

## Iteration 4: UAT, Test Suite Enhancement & Client Onboarding
**Duration:** 3 weeks
**Effort:** 100 person hours

### Goal
The goal of this iteration is to validate the complete, end-to-end system with end-users (collaboration managers), harden the application by **significantly enhancing the existing automated test suite** to cover all new features, and deliver the final product with comprehensive documentation and training.

### Tasks

* **1. Automated Test Suite Enhancement:**
    * **Audit existing tests** to identify coverage gaps.
    * **Write new unit tests** (e.g., using Jest) for all new logic from Iteration 3:
        * `/api/autofill`: Test EMTAK mapping, Google Search filtering, and CSV parsing logic.
        * `/api/update-staff`: Test Gemini JSON parsing, duplicate handling (UC-8 logic), and Notion relation-setting.
    * **Mock all external API calls** (Notion, Gemini, Google) to test the functions in isolation.
* **2. CI Pipeline Enhancement:**
    * **Verify and update** the existing Vercel CI pipeline configuration to ensure it correctly runs the *entire* enhanced test suite (`npm test`) on every pull request.
    * Confirm that the build fails and blocks a PR merge if any new or existing tests fail.
* **3. System Hardening & Error Handling:**
    * Implement robust `try...catch` blocks and error handling in both Vercel functions, especially for new API calls.
    * Add specific checks for bad data (e.g., `Registrikood` not found, invalid `Veebileht` URL, failed AI response).
* **4. User Acceptance Testing (UAT):**
    * Prepare formal UAT test cases (e.g., "Test UC-1: Successful Autofill", "Test UC-8: Staff Sync").
    * Conduct a **live UAT session** with the collaboration managers, allowing them to use the system on their own.
    * Collect, document, and triage all feedback and bugs discovered during UAT.
* **5. Onboarding & Documentation:**
    * Write a concise **User Guide** for the collaboration managers and host it in their Notion workspace.
    * Schedule and conduct a handover session for the client team.
* **6. Final Deployment:**
    * Fix all critical and high-priority bugs identified during UAT.
    * Deploy the final, stable version of the project to the main Vercel URL.
    * Hand over all project documentation and source code.

### Testing
* **Formal User Acceptance Testing (UAT)** is the primary testing activity of this iteration.
* All new automated tests (unit/integration) must pass in the CI pipeline.

### Deliverables
* A **stable, production-ready, and client-approved** Notion add-on.
* A complete **User Guide** and **Training Video**.
* A **UAT Sign-off Report** (documenting that the client has tested and accepted the features).
* An **enhanced and comprehensive test suite** that is fully integrated into the existing CI pipeline.
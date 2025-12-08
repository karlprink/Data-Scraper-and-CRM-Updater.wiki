## 📝 Peer Review - Iteration 3

**Team:** Data-Scraper-and-CRM-Updater
**Reviewer:** HME Risk (A29)
**Date:** 2025-11-29

---

## 1. Code Review

After analyzing the source code repository, the following bugs, design issues, and anti-patterns were identified:

### A. Critical Configuration Issues 🚨

* **Hardcoded Dummy Values:**
    In `api/config.py`, the Google configuration returns hardcoded string literals (**"dummy\_key"**, **"dummy\_id"**) instead of the environment variables loaded lines before. This effectively breaks the **Google Custom Search** functionality unless the code is manually edited in production.

* **AI Model Dependency:**
    In `api/gemini.py`, the model is hardcoded as **'gemini-2.5-flash-lite'**. Relying on specific "lite" or experimental version tags is risky as they can be deprecated quickly.

### B. Anti-Patterns & Design Issues 🛠️

* **Code Duplication (DRY Violation):**
    The logic for mapping company data to Notion properties (`_prepare_notion_properties`) is **duplicated** in both `api/sync.py` and `src/ui/streamlit_app.py`. Any changes to the business logic must be applied in two places, increasing the risk of inconsistency.

* **Fragile JSON Parsing:**
    In `api/gemini.py`, the code attempts to strip Markdown formatting manually using **`.lstrip("```json")`**. A more robust parsing method should be used.

### C. Inconsistency 🌍

* **Notion API Versioning:**
    `api/clients/notion_client.py` hardcodes **`"Notion-Version": "2022-06-28"`**. It seems there should be some more actual version than a more than 3-year-old one.

* **Mixed Languages:**
    The code comments switch between **English and Estonian**. This is confusing for international students. Since this project is part of a shared course, **all comments should be in English** so everyone can understand and work on the code.

---

## 2. Installation Test

**Status: Partial Success / Issues Found** ⚠️

### Problems Faced:

* **Missing Environment Template:**
    The project relies heavily on environment variables, but there is **no `.env.example` file**. Identifying the required keys required reading the source code (`api/config.py` and `api/staff_update_services/staff_config.py`).
* **Ambiguous Entry Points:**
    It was unclear whether the intended usage was via the Python CLI (`main.py`) or the web interface (`src/ui/streamlit_app.py`).
* **Module Path Issues:**
    Running `python src/ui/streamlit_app.py` directly caused import errors because `src` and `api` are sibling directories, but the imports assume a specific root context.

### Proposed Solutions ✅

* **Add `.env.example`:**
    Create a file listing `NOTION_API_KEY`, `NOTION_DATABASE_ID`, `GOOGLE_API_KEY`, etc.
* **Unified Launcher:**
    Create a **`run.py`** or **`Makefile`** that sets up the `PYTHONPATH` correctly before launching Streamlit or the CLI.
* **Documentation:**
    Update the **`README`** to explicitly state the startup commands (e.g., `streamlit run src/ui/streamlit_app.py`).

---

## 3. Acceptance Tests

We verified the functionality against the requirements for Iteration 3. **NB! The acceptance tests were conducted solely through code review, as it was not possible to launch the project.**

### A. Auto-Fill Feature (US1-US5)

**Status: Pass**
* **Verification:** The logic in `api/autofill.py` and `api/sync.py` correctly fetches the page ID, extracts the registry code, and updates Notion properties. The caching mechanism in `api/csv_loader.py` effectively reduces redundant network requests.

### B. AI Staff Scraper (US7)

**Status: Pass**
* **Verification:** The `/api/update-staff` endpoint correctly integrates with Google Gemini.
* **Observation:** The prompt engineering in `api/gemini.py` is robust, specifically handling Estonian role titles (**"Tegevjuht"**, **"Müügijuht"**) and fixing "reversed" email addresses (anti-scraping measure), which demonstrates **good attention to detail**.

### C. Duplicate Prevention

**Status: Pass (with Note)**
* **Verification:** `api/staff_update_services/notion_staff_service.py` implements a **"Delete then Create"** strategy.
* **Note:** While this prevents duplicates, **deleting the page removes any manual notes or content** added to that specific staff member's page in Notion. An **"Update if exists, Create if new"** strategy would be less destructive.

### D. Smart Linking

**Status: Pass**
* **Verification:** The system correctly links new staff members to the parent Company page using the Notion **Relation property**.
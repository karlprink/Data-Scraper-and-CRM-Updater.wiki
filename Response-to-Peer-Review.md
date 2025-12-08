### 1. Code Review Updates

#### A. Critical Configuration Issues & C. Inconsistency (Notion Version)
* **Resolved:** All configuration variables, including the Notion API version (`Notion-Version`) and the AI model tag (e.g., `'gemini-2.5-flash-lite'`), have been externalized. They are now correctly loaded from environment variables (e.g., `GOOGLE_API_KEY`, `GOOGLE_CUSTOM_SEARCH_ID`, `NOTION_API_VERSION`, `AI_MODEL_NAME`), eliminating all hardcoded values.

#### B. Anti-Patterns & Design Issues
* **Code Duplication (DRY Violation):** We acknowledge the duplication of the `_prepare_notion_properties` logic. This was done to accommodate the technical requirement of having the Streamlit application's logic contained within a single class for easier initial deployment.
* **Justification:** This duplication is considered temporary. The Streamlit front-end is slated for removal, and the final solution will only rely on the Python CLI (`main.py`) and a Notion-based plugin. Once the Streamlit code is removed, the duplication issue will be resolved.

#### C. Inconsistency (Mixed Languages)
* **Resolved:** All code comments have been standardized and translated into **English**.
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
**Effort:** 150 person hours  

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
- Develop and integrate UI feedback notifications (loading, success, error).  

### Testing  
- Conduct unit and integration testing for the complete autofill workflow, from UI submission to successful Notion page update.  

### Deliverables  
- A functional and deployed "Autofill Single Company" feature.  
- The backend service capable of scraping and processing data from the Business Register.  
- The frontend integrations for initiating the autofill.  
- Unit and integration test reports.  


---

## Iteration 3: Implementation of Batch Update & Review Feature  
**Duration:** 3 weeks  
**Effort:** 180 person hours  

### Goal  
The goal of this iteration is to implement the batch data update process, including the human-in-the-loop review interface for verifying and approving data changes.  

### User Stories / Use Cases to Implement  
- **Batch Update CRM:**  
  As a collaboration manager, I want to trigger a data refresh for all companies in my CRM at once, so that I can ensure all my partner data is current without checking each entry individually.  

- **Review and Approve Changes:**  
  As a collaboration manager, I want to review and approve any data changes found by the system before they are saved, so that I can maintain control over data accuracy.  

### Tasks  
- Design the UI for the "human-in-the-loop" review dashboard, showing current vs. new data.  
- Develop the backend logic to iterate through all Notion companies, excluding those flagged "Do Not Update".  
- Extend the scraping module to fetch data from Teatmik.ee and company websites.  
- Implement the data comparison logic to detect discrepancies.  
- Implement the backend logic to flag companies with discrepancies and populate the review dashboard.  

### Testing  
- Conduct unit testing for the data comparison and multi-source scraping modules.  
- Conduct end-to-end testing for the full batch update and review workflow.  

### Deliverables  
- A functional Batch Update feature that processes all companies in the CRM.  
- A functional "Human-in-the-Loop" review dashboard where changes can be approved or rejected.  
- Unit and end-to-end test reports.  


---

## Iteration 4: Final Features and Cleanup  
**Duration:** 3 weeks  
**Effort:** 80 person hours  

### Goal  
The goal of this final iteration is to implement the automatic company categorization feature, conduct comprehensive testing across the entire application, and prepare all documentation for the final project handover.  

### User Stories / Use Cases to Implement  
- **Automatic Company Categorization:**  
  As a collaboration manager, I want the system to automatically suggest a category for a company based on its data, so that I can organize and filter my CRM more efficiently.  

### Tasks  
- Implement the logic to analyze scraped data and classify a company into a category.  
- Conduct full regression testing of all features (single autofill, batch update, review).  
- Address all outstanding bugs and incorporate user feedback.  
- Finalize the documentation for all features.  

### Testing  
- Perform final User Acceptance Testing (UAT) with the client.  

### Deliverables  
- A functional "Automatic Company Categorization" feature.  
- A stable, production-ready version of the complete application.  
- Final system documentation (User and Developer Guides).  

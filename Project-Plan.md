# Project Plan

## 1. Roles & Responsibilities
- **Smaragda (Project Manager)** – Responsible for communication with the client, clarifying requirements, and overseeing the workflow.  
- **Karl (Backend Developer)** – Implements data collection (scraping, API queries), data processing, and integration with Notion/Google Sheets.  
- **Armin (Frontend / Dashboard Developer)** – Builds the validation interface (“human-in-the-loop” dashboard) where users can approve or reject scraped data.  
- **Tuudur (Data Engineer / QA)** – Manages data sources (Business Register, LinkedIn, company websites, social media), data cleaning, and quality control.  

## 2. Communication Means
- **GitHub Wiki & Issues** – Project documentation and task tracking.  
- **Messenger** – Team communication and quick information exchange.  
- **Weekly Meeting** – Weekly check-in with the team to review progress, discuss issues, and plan next steps.  
- **Email (formal updates)** – Formal communication with the client.  

## 3. Work Process

### 1. Requirements Finalization
- Confirm the exact scope of data collection, update frequency, and validation needs with the client.  
- Clarify API vs. scraping options (e.g., Business Register API).  

### 2. Architecture & Design
- Define the workflow: CRM export → scraping/API → data cleaning → validation interface → back to Notion/Google Sheets.  
- Select tools and frameworks (Python for scraping, Notion API / Google Sheets API, lightweight web dashboard).  

### 3. Implementation
- **Sprint 1**: Basic CRM export/import functionality.  
- **Sprint 2**: Data collection (Business Register, websites, LinkedIn).  
- **Sprint 3**: Validation dashboard prototype.  

### 4. Testing & Validation
- Unit and integration testing.  
- Pilot test with a small sample of CRM data.  
- Gather feedback on the validation interface.  

### 5. Deployment & Documentation
- Deploy the script on a server.  
- Provide user manuals and update the wiki.  

### 6. Handover
- Deliver fully documented code and instructions to the client.  
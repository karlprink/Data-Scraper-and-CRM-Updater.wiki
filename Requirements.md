The following user stories apply to any situation where the CRM is updated by the system, whether it is done by auto-filling the information of a single company or via a batch update initiated my the collaboration manager.

| ID | User Stories - regarding scraping | Priority |
| :--- | :--- | :--- |
| 1 | As a collaboration manager, I want the system to be able to overwrite existing or missing data with the information from the Business Register data (CSV), so that I can ensure my CRM records are based on the most current official data. | Must have |
| 2 | As a collaboration manager, I want the datasource (CSV) provided by the add-on to be refreshed daily, so that I can trust the information in my CRM and make well-informed decisions. | Must have |


The following user stories apply to a situation where the collaboration manager auto-fills the information of a single company.

| ID | User Stories - regarding auto-fill | Priority |
| :--- | :--- | :--- |
| 3 | As a collaboration manager, I want to automatically populate a company's profile by submitting its Business Registry Code, so that I can save time and reduce manual data entry errors. | Must have |
| 4 | As a collaboration manager, I want to start the auto-fill process directly from a company page, so that I do not have to undertake any extra steps and can easily begin importing data. | Must have |
| 5 | As a collaboration manager, I want the system to fill in all the information it can find from the business register's CSV file, even if some details are missing from the source, so that I get as much data as possible automatically and know what I need to complete manually. | Must have |
| 6 | As a collaboration manager, I want to be notified of a technical failure when the system can't connect to a data source, so that I know to try again later instead of re-entering the code. | Must have |
| 7 | As a collaboration manager, I want the system to automatically assign a field of activity for a company based on its data, so that I can organize and filter my CRM more efficiently. | Should have |
| 8 | As a collaboration manager, I want to be notified immediately if a Business Registry Code is invalid or can't be found in the CSV file, so that I can correct the code without wasting time. | Must have |


The following user stories apply to a situation where the collaboration manager initiates a company's AI staff update.

| ID | User Stories - regarding CRM company's AI staff updates | Priority |
| :--- | :--- | :--- |
| 9 | As a collaboration manager, I want to access all of the related staff members directly on a company's Notion page, so that I can quickly identify key contacts. | Must have |
| 10 | As a collaboration manager, I want to initiate the contact info update from a company's page (seperate button), so that I do not have to navigate to somewhere else (eg. contacts database) | Must have |
| 11 | As a collaboration manager, I want to automatically extract key staff contacts (like name, role, phone number and email) from a company's website, so that I have the most up-to-date information for outreach without having to manually search the page. | Must have |
| 12 | As a collaboration manager, I want the update process to stop and notify me if company's website is unavailable, so that I know the process failed and can try again later. | Should have |
| 13 | As a collaboration manager, I want the system to save new staff contacts into a separate "Contacts" database, so the company's main page isn't overcrowded. | Must have |
| 14 | As a collaboration manager, I want new contacts in the "Contacts" database to be automatically linked via a Relation to the correct company page so that it does not have to be done manually in notion GUI. | Should have |
| 15 | As a collaboration manager, I want the system to return "No data found" message and not fill any of the fields if the AI cannot find any staff info on the website. | Should have |

The following user stories apply to the Google search capabilities for the company's website lookup, if it is missing from the datasource.

| ID | User Stories - regarding website lookup with google search | Priority |
| :--- | :--- | :--- |
| 16 | As a collaboration manager, I want the system to automatically find a company's website using Google Search if it's missing from the register so that we have website info present in the CRM | Should have |
| 17 | As a collaboration manager, I want the Google Search to be smart enough to skip results from data registers (like Teatmik.ee), so I get the real company homepage | Should have |


The following user stories apply to the CRUD capabilities of the CRM.

| ID | User Stories - regarding CRUD | Priority |
| :--- | :--- | :--- |
| 18 | As a collaboration manager, I want to be able to manually add new data to the data fields, so that I can easily add information not found by scraping. | Must have |
| 19 | As a collaboration manager, I want to be able to have access information in my CRM at all times. | Must have |
| 20 | As a collaboration manager, I want to be able to edit the data fields that were filled by the system, so that I can correct any inaccuracies or add supplementary information. | Must have |
| 21 | As a collaboration manager, I want to be able to delete the data from any of the filled data fields, so that I can remove outdated or irrelevant information to keep my CRM clean. | Must have |
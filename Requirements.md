The following user stories apply to any situation where the CRM is updated by the system, whether it is done by auto-filling the information of a single company or via a batch update initiated my the collaboration manager.

| ID | User Stories - regarding scraping | Priority |
| :--- | :--- | :--- |
| 1 | As a collaboration manager, I want the system to be able to overwrite existing or missing data with the information from the available data sources, so that I can ensure my CRM records are based on the most current official data. | Must have |
| 2 | As a collaboration manager, I want the system to gather information from multiple sources like the Business Register and Teatmik.ee, so that the updated company profiles are as complete and comprehensive as possible. | Should have |
| 3 | As a collaboration manager, I want the system to find and extract contact details like emails and key personnel from various websites, so that my CRM contains actionable information beyond the basic registry data. | Should have |


The following user stories apply to a situation where the collaboration manager auto-fills the information of a single company.

| ID | User Stories - regarding auto-fill | Priority |
| :--- | :--- | :--- |
| 4 | As a collaboration manager, I want to automatically populate a company's profile by submitting its Business Registry Code, so that I can save time and reduce manual data entry errors. | Must have |
| 5 | As a collaboration manager, I want a clear button to start the auto-fill process from a company page, so that I can easily begin importing data. | Should have |
| 6 | As a collaboration manager, I want the system to fill in all the information it can find, even if some details are missing from the sources, so that I get as much data as possible automatically and know what I need to complete manually. | Should have |
| 7 | As a collaboration manager, I want to be notified of a technical failure when the system can't connect to a data source, so that I know to try again later instead of re-entering the code. | Should have |
| 8 | As a collaboration manager, I want the system to automatically suggest a category for a company based on its data, so that I can organize and filter my CRM more efficiently. | Should have |
| 9 | As a collaboration manager, I want to be notified immediately if a Business Registry Code is invalid or can't be found, so that I can correct the code without wasting time. | Could have |
| 10 | As a collaboration manager, I want to see a hint about the correct format of the Business Registry Code, so that I can enter it correctly on the first try. | Could have |
| 11 | As a collaboration manager, I want to see a loading indicator after submitting a request, so that I know the system is actively fetching the data and has not frozen. | Could have |
| 12 | As a collaboration manager, I want to receive a success notification when the auto-fill is complete, so that I have clear confirmation the data was populated correctly. | Could have |


The following user stories apply to a situation where the collaboration manager initiates a batch update.

| ID | User Stories - regarding CRM batch updates | Priority |
| :--- | :--- | :--- |
| 13 | As a collaboration manager, I want to initiate a data update for all companies at once, so that I can start the process of refreshing my entire CRM with a single action. | Must have |
| 14 | As a collaboration manager, I want to flag certain companies to be excluded from the batch update, so that I can protect manually curated information from being overwritten. | Must have |
| 15 | As a collaboration manager, I want the system to only save a change after I have explicitly accepted it, so that I can be confident no unverified data is added to my CRM. | Must have |
| 16 | As a collaboration manager, I want the system to compare newly found information against my existing CRM data, so that I only need to review actual changes. | Should have |
| 17 | As a collaboration manager, I want the system to automatically skip companies with no data changes, so that the update process is faster and I'm not bothered with unnecessary notifications. | Should have |
| 18 | As a collaboration manager, I want to be able to accept or reject each proposed data change individually, so that I have granular control over the information being updated. | Should have |
| 19 | As a collaboration manager, I want the update process to stop and notify me if a critical data source is unavailable, so that I know the process failed and can try again later. | Should have |
| 20 | As a collaboration manager, I want to see the real-time progress of the batch update, so that I know the process is working and can estimate when it will be complete. | Could have |
| 21 | As a collaboration manager, I want the system to flag companies with potential data changes for my review, so that I can personally verify the information before it's updated. | Could have |


The following user stories apply to the CRUD capabilities of the CRM.

| ID | User Stories - regarding CRUD | Priority |
| :--- | :--- | :--- |
| 22 | As a collaboration manager, I want to be able to manually add new data to the data fields, so that I can easily add information not found by scraping. | Must have |
| 23 | As a collaboration manager, I want to be able to have access information in my CRM at all times. | Must have |
| 24 | As a collaboration manager, I want to be able to edit the data fields that were filled by the system, so that I can correct any inaccuracies or add supplementary information. | Must have |
| 25 | As a collaboration manager, I want to be able to delete the data from any of the filled data fields, so that I can remove outdated or irrelevant information to keep my CRM clean. | Must have |
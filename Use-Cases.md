| Use Case 1 | Auto-fill |
| :--- | :--- |
Related Requirements: | 1-12
Initiating Actor: | Collaboration manager
Actor’s goal: | To auto-fill the information of a single company. 
Participating Actors: | No additional actors
Preconditions: | Notion plugin is installed, collaboration manager has opened the CRM page, selected an entry from it and opened its details.
Postconditions: | The selected entry in the CRM has its fields auto-filled. No other state should be changed.
Flow of events for main success scenario: | -> 1. The collaboration manager fills in a registry code of a company in the appropriate field. <br> -> 2. Collaboration manager clicks “auto-fill” <br> <- 3. The system responds by filling out all other fields in the selected entry. <br> <- 4. The system informs the collaboration manager that all fields were successfully filled.
Flow of events for extensions (Alternate Scenarios): | -> 1a. The collaboration manager fills in an invalid registry code in the appropriate field or leaves the field empty. <br> -> 2a. Collaboration manager clicks “auto-fill” <br> <- 3a. The system replies with an error message, informing the collaboration manager that the registry code is invalid or missing. <br> -> 1b. The collaboration manager fills in a registry code of a company in the appropriate field.<br> -> 2b. Collaboration manager clicks “auto-fill” <br> <- 3b. The system is unable to scrape at least a part of the data and leaves the fields partially empty. <br><- 4b. The system informs the collaboration manager that some fields were left empty.


| Use case 2 | Batch update |
| :--- | :--- |
Related Requirements: | 1-3, 13-21
Initiating Actor: | Collaboration manager
Actor’s goal: | To update all non-excluded entries in CRM.
Participating Actors: | No additional actors
Preconditions: | Notion plugin is installed, collaboration manager has opened the CRM page and clicked on a button labeled “update all entries” (or equivalent wording).
Postconditions: | All non-excluded entries in the CRM are updated, no other state should be changed.
Flow of events for main success scenario: | <- 1. The system informs the collaboration manager that a batch update has started and displays a progress bar. | <- 2. After batch job has finished, the system shows the collaboration manager all differences between the data in the CRM and what was scraped. <br> -> 2. The Collaboration manager can choose to individually accept or reject each individual change. <br> <- 3. If the collaboration manager chooses to accept a change, appropriate entries in the CRM are updated, if not, changes are discarded.
Flow of events for extensions (Alternate Scenarios): | <- 1a. The system cannot access a critical data source and displays an error informing the collaboration manager of that. <br> -> 2a. The collaboration manager can choose to either continue with the update (continuing from the main success scenario step 1) or terminate the update.


| Use Case 3 | Excluding an entry from batch updates |
| :--- | :--- |
Related Requirements: | 14
Initiating Actor: | Collaboration manager
Actor’s goal: | To exclude an entry in the CRM from being included in batch updates.
Participating Actors: | No additional actors
Preconditions: | Notion plugin is installed, collaboration manager has opened the CRM page, selected an entry from it and opened its details. The entry was previously not excluded from batch updates.
Postconditions: | The entry is blacklisted from being included in future batch updates.
Flow of events for main success scenario: | -> 1. Collaboration manager clicks on a toggle marked "exclude this entry from batch updates" (or equivalent wording) <br> <- 2. The system adds the entry to the blacklist. <br> <- 3. The system gives visual indication that the entry has been excluded from future batch jobs.
Flow of events for extensions (Alternate Scenarios): | None. If the system is unable to add the company to the blacklist, then something has gone so wrong that we expect a crash.


| Use Case 4 | (Re)including an entry in batch updates |
| :--- | :--- |
Related Requirements: | 14
Initiating Actor: | Collaboration manager
Actor’s goal: | To include an entry in the CRM in batch updates.
Participating Actors: | No additional actors
Preconditions: | Notion plugin is installed, collaboration manager has opened the CRM page, selected an entry from it and opened its details. The entry was previously excluded from batch updates.
Postconditions: | The entry is removed from the blacklist of being included in future batch updates.
Flow of events for main success scenario: | -> 1. Collaboration manager clicks on a toggle marked "exclude this entry from batch updates" (or equivalent wording) <br> <- 2. The system removes the entry from the blacklist. <br> <- 3. The system gives visual indication that the entry will be included in future batch jobs.
Flow of events for extensions (Alternate Scenarios): | None. If the system is unable to remove the company from the blacklist, then something has gone so wrong that we expect a crash.


| Use Case 5 | Adding new data to an empty field |
| :--- | :--- |
Related Requirements: | 22
Initiating Actor: | Collaboration manager
Actor’s goal: | To add manually add new data to an empty field.
Participating Actors: | No additional actors
Preconditions: | Notion plugin is installed, collaboration manager has opened the CRM page, selected an entry from it and opened its details.
Postconditions: | A previously empty data field is filled in the CRM entry.
Flow of events for main success scenario: | -> 1. The collaboration manager selects the empty data field and enters new data. <br> <- 2. The system updates the data field.
Notes: | This is a core functionality in notion. Our system just has to not interfere with it.


| Use Case 6 | Accessing data in the CRM |
| :--- | :--- |
Related Requirements: | 23
Initiating Actor: | Collaboration manager
Actor’s goal: | To access the details of an entry in the CRM.
Participating Actors: | No additional actors
Preconditions: | Notion plugin is installed, collaboration manager has opened the CRM page.
Postconditions: | Details of an entry are displayed to the collaboration manager.
Flow of events for main success scenario: | -> 1. The collaboration manager selects an entry from the CRM. <br> <- 2. The system displays the details of the entry to the user.
Notes: | This is a core functionality in notion. Our system just has to not interfere with it.


| Use Case 7 | Updating data in the CRM |
| :--- | :--- |
Related Requirements: | 24
Initiating Actor: | Collaboration manager
Actor’s goal: | To add manually update a data field.
Participating Actors: | No additional actors
Preconditions: | Notion plugin is installed, collaboration manager has opened the CRM page, selected an entry from it and opened its details.
Postconditions: | A data field in the entry is updated.
Flow of events for main success scenario: | -> 1. The collaboration manager selects a data field and enters new data. <br> <- 2. The system updates the data field.
Notes: | This is a core functionality in notion. Our system just has to not interfere with it.


| Use Case 8 | Deleting data in a non-empty field |
| :--- | :--- |
Related Requirements: | 25
Initiating Actor: | Collaboration manager
Actor’s goal: | To add manually remove data from a non-empty field.
Participating Actors: | No additional actors
Preconditions: | Notion plugin is installed, collaboration manager has opened the CRM page, selected an entry from it and opened its details.
Postconditions: | The contents of a non-empty data field in the selected entry are removed.
Flow of events for main success scenario: | -> 1. The collaboration manager selects a non-empty data field and deletes its contents. <br> <- 2. The system removes the contents of the data field.
Notes: | This is a core functionality in notion. Our system just has to not interfere with it.
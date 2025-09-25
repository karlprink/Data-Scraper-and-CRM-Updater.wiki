
Use Case UC-1 | Name
---- | ----
Related Requirements: | 1-12
Initiating Actor: | Collaboration manager
Actor’s goal: | To add a new entry into the CRM
Participating Actors: | No additional actors
Preconditions: | Notion plugin is installed, collaboration manager has opened the CRM page, clicked on “Add new company” (or equivalent wording), entered the registry code and clicked “autofill”.
Postconditions: | The newly created entry in the CRM has its fields autofilled. No other state should be changed.
Flow of events for main success scenario: | -> 1. Collaboration manager adds a new entry to the CRM <br> -> 2. The collaboration manager fills in a registry code of a company in the appropriate field.<br>-> 3. Collaboration manager clicks “autofill”<br><- 4. The system responds by filling out all other fields in the newly added company.
Flow of events for extensions (Alternate Scenarios): | -> 1a. Collaboration manager adds a new entry to the CRM<br>-> 2a. The collaboration manager fills in an invalid registry code in the appropriate field or leaves the field empty.<br>-> 3a. Collaboration manager clicks “autofill”<br><- 4a. The system gives an error message, informing the collaboration manager that the registry code is invalid or missing.<br>-> 1b. Collaboration manager adds a new entry to the CRM<br>-> 2b. The collaboration manager fills in a registry code of a company in the appropriate field.<br>-> 3b. Collaboration manager clicks “autofill”<br><- 4b. The system is unable to scrape at least a part of the data and leaves the fields partially empty.<br><- 5b. The system informs the collaboration manager that some fields were left empty.

Use Case UC-2 | Name
---- | ----
Related Requirements: | 13-23
Initiating Actor: | Collaboration manager
Actor’s goal: | To update all entries in CRM.
Participating Actors: | No additional actors
Preconditions: | Notion plugin is installed, collaboration manager has opened the CRM page, and clicked on “update all entries” (or equivalent).
Postconditions: | All non-excluded entries in the CRM are updated, no other state should be changed.
Flow of events for main success scenario: | -> 1. Collaboration manager clicks “update all entries”.<br><- 2. The system shows the collaboration manager all differences between the data in the CRM and what was scraped.<br>-> 3. The Collaboration manager can choose to accept or reject the update.<br><- 4. If the collaboration manager chooses to accept the change, appropriate entries in the CRM are updated, if not, changes are discarded.
Flow of events for extensions (Alternate Scenarios): | -> 1a. Collaboration manager clicks “update all entries”.<br><- 2a. The system cannot access a critical data source and displays a notification informing the collaboration manager of that.<br>-> 3a. The collaboration manager can choose to either continue with the update (continuing from the main success scenario step 2) or terminate the update.
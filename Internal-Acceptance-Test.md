# Internal Acceptance Test

This page documents the results of internal acceptance testing performed on the system’s core functionality. The purpose of this testing was to verify that key use cases work as expected in a real usage scenario before further rollout. All tests were executed manually, and the outcomes are recorded to confirm correct behavior or to identify potential issues requiring follow-up.

## UC-1 Test Result

The auto-fill functionality was tested on a company page in Notion. The system correctly read the provided Registrikood, retrieved the corresponding company data from the Business Register CSV, and populated the relevant Notion fields. The EMTAK code was mapped successfully to the appropriate activity category, and a valid company website was added when available. The page was updated as expected, and no issues were observed.

### Status: Pass

## UC-2 Test Result

The Update Staff functionality was tested on a company page in Notion. The system correctly read the Veebileht URL, sent it to the Gemini API, received a JSON list of staff contacts, and created new pages for each contact in the Contacts database with the expected fields populated (name, role, email, phone). Each created contact was correctly linked back to the company via the Relation property, and the company page updated to display the newly added contacts. No issues were observed.

### Status: Pass

## UC-3 Test Result

The auto-fill functionality was re-run on a previously populated company page. The system correctly read the existing Registrikood, retrieved the latest available data from the Business Register CSV, and updated all managed fields with the new values. Fields not managed by the system and any manually entered data were preserved. The activity category mapping was refreshed successfully, and the website lookup logic was only executed_topics when the website field was empty. The page was updated as expected with no data loss or unexpected changes.

### Status: Pass

## UC-4 Test Result

The Update Staff functionality was tested on a company page that already contained linked contacts from a previous run. The system fetched the latest staff list from the Gemini API, retrieved the existing linked contacts via the Notion API, and processed the new results without creating duplicates. Existing contacts were correctly updated when matching by name or email, and new staff members were added as new contact pages and linked to the company. No duplicate contact pages were created, and previously linked contacts not present in the new staff list remained unchanged as expected. No issues were observed.

### Status: Pass

## UC-5 Test Result

The Business Register data refresh logic was tested by triggering the auto-fill functionality. The system correctly checked the local cache for the existing CSV file and evaluated its last modified timestamp. When the cached file was younger than 24 hours, the system reused the local data without downloading a new file. When the cache was expired, the system successfully downloaded a fresh CSV file, replaced the local cache, and logged the update event with a timestamp. In case of a simulated download failure, the system correctly fell back to using the existing cached data and logged a warning. The autofill process continued without interruption.

### Status: Pass

## UC-6 Test Result

System configuration management was tested using environment variables in Vercel. API keys for external services (Gemini, Google) are stored and managed centrally in the Vercel environment rather than in Notion. This setup allows keys to be updated or rotated quickly without modifying application code or database content. Changes made in Vercel were applied immediately and were correctly used in subsequent auto-fill and staff update operations. The configuration approach proved reliable and convenient, and all functionality worked as expected.

### Status: Pass

# How to bulk cancel Work Orders with Fracttal HUB?

- **Source URL:** https://help.fracttal.com/hc/en-us/articles/40705020015757-How-to-bulk-cancel-Work-Orders-with-Fracttal-HUB
- **Source Type:** Official Vendor
- **Format:** Zendesk Help Center API
- **Retrieved:** 2026-12-23

---

With Fracttal Hub , it is possible to automate the bulk cancellation of Work Orders (WOs) by integrating your Fracttal instance with Google Sheets . This functionality is ideal for optimizing management and saving time when deactivating WOs that will no longer be executed.

This practical guide shows how to configure and run this process in four phases : Google Cloud configuration, Fracttal configuration, spreadsheet preparation, and flow execution.

## Phase 1: Google Cloud Platform (GCP) Configuration

Before interacting with Fracttal, you must configure the Google Cloud environment to authorize access to Google Sheets.

- Access GCP with your Google account and click the project selector in the top bar next to the log
Access GCP with your Google account and click the project selector in the top bar next to the log

- If you do not have a project, click “New project” , assign it a descriptive name (e.g., Cancel WOs), and click “Create.”
You must enable the APIs that allow Fracttal to read and write data in Google Drive and Sheets.

- In the main search bar, go to “APIs & Services.”
In the main search bar, go to “APIs & Services.”

- Click “+ ENABLE APIS AND SERVICES.”
Click “+ ENABLE APIS AND SERVICES.”

- Search for and enable the following APIs, one by one: Google Drive API Drive Labels API Google Drive Activity API Google Sheets API
Search for and enable the following APIs, one by one:

- Google Drive API
Google Drive API

- Drive Labels API
Drive Labels API

- Google Drive Activity API
Google Drive Activity API

- Google Sheets API
Google Sheets API

- For each API, select it from the results and click “Enable.”
For each API, select it from the results and click “Enable.”

The service account will act as a “robot user” that Fracttal uses to securely access your spreadsheet.

- Under APIs & Services , go to Credentials in the left menu.
- Click “+ CREATE CREDENTIALS” and select Service account .
Click “+ CREATE CREDENTIALS” and select Service account .

- Assign a name to the service account (e.g., cancel-wos ). The ID will be generated automatically.
Assign a name to the service account (e.g., cancel-wos ). The ID will be generated automatically.

- Click “Create and continue” , then “Done.” .
- Back in the Service Accounts list, click the account you just created and go to the Keys tab.
- Click “Add key” ▸ “Create new key.”
Click “Add key” ▸ “Create new key.”

- Select JSON as the key type (recommended) and click “Create.”
Select JSON as the key type (recommended) and click “Create.”

## Phase 2: Fracttal One Configuration

Now configure the connection in Fracttal so it can use the Google credentials.

- In your Fracttal One instance, go to Settings ▸ Auxiliary Catalogs ▸ Connections and click ( + ) to add a new connection.
In your Fracttal One instance, go to Settings ▸ Auxiliary Catalogs ▸ Connections and click ( + ) to add a new connection.

- In the Type field, select Google Sheet (Service Account) .
In the Type field, select Google Sheet (Service Account) .

- Complete the form fields using the information from the .json file downloaded earlier.
Complete the form fields using the information from the .json file downloaded earlier.

- Click “Save.”
Click “Save.”

The API user that will execute the flow must have permission to modify WOs.

- Go to Settings ▸ API Connections ▸ Consumers / OAuth .
Go to Settings ▸ API Connections ▸ Consumers / OAuth .

- Make sure you have a consumer created and associated with a Permission Group that allows editing WOs. (See article: Create OAuth consumers .)
Make sure you have a consumer created and associated with a Permission Group that allows editing WOs. (See article: Create OAuth consumers .)

- To verify permissions, go to Settings ▸ User Accounts ▸ Permissions .
To verify permissions, go to Settings ▸ User Accounts ▸ Permissions .

- Select the corresponding permission group and ensure that under Tasks ▸ Work Orders ▸ In Progress , the Edit option is enabled.
Select the corresponding permission group and ensure that under Tasks ▸ Work Orders ▸ In Progress , the Edit option is enabled.

This permission allows the WO status to be changed to Canceled .

## Phase 3: Preparing and Executing the Process

With the configurations complete, the next step is preparing the data.

- Create a new spreadsheet in Google Sheets .
Create a new spreadsheet in Google Sheets .

- Name it descriptively (e.g., Cancel WOs ).
Name it descriptively (e.g., Cancel WOs ).

- In the first row, create the following columns:
In the first row, create the following columns:

- A : folio – WO IDs to be canceled
A : folio – WO IDs to be canceled

- B : user_code – Fracttal user code that will register the cancellation
B : user_code – Fracttal user code that will register the cancellation

- C : work_orders_status_cancel – Cancellation reason (must exactly match an existing reason in Fracttal)
C : work_orders_status_cancel – Cancellation reason (must exactly match an existing reason in Fracttal)

- D : note – Optional cancellation note
D : note – Optional cancellation note

- Critical step: Click “Share” and add the service account email ( client_email from the .json file). Assign it the Editor role. This is mandatory for Fracttal to read and write to the sheet.
Critical step: Click “Share” and add the service account email ( client_email from the .json file). Assign it the Editor role.

This is mandatory for Fracttal to read and write to the sheet.

To avoid errors, only attempt to cancel WOs that meet the following criteria:

- In Fracttal One , go to Task Plan ▸ Work Orders and switch to List View .
In Fracttal One , go to Task Plan ▸ Work Orders and switch to List View .

- Apply these filters: Status: In Progress
Apply these filters:

- Status: In Progress
Status: In Progress

- Progress Percentage: = 0
Progress Percentage: = 0

- Task Status: Not Started
Task Status: Not Started

Click Apply Filters.

Export the results using Bulk Export data (.xlsx or .csv).

Copy the WO IDs into the folio column of your Google Sheet.

Where to find user_code

- Go to the Human Resources catalog.
Go to the Human Resources catalog.

- Search for the user and copy the value from the Code field.
Search for the user and copy the value from the Code field.

Fill in the user_code , work_orders_status_cancel , and note columns for all rows.

## Phase 4: Configure and run the flow in Fracttal Hub

With the spreadsheet ready and the data prepared, the final step is to build the automation in Fracttal Hub.

- Go to Fracttal Hub and create a new flow. Assign it a clear description.
Go to Fracttal Hub and create a new flow. Assign it a clear description.

#### Configure the trigger

- Click on the Trigger , then in the right-side menu, select Manual as the Event and save the changes.
Click on the Trigger , then in the right-side menu, select Manual as the Event and save the changes.

#### Configure Source

- Click on the Source node.
Click on the Source node.

- In the Module field, select GoogleSheet.
- In Connection , choose the connection you created in Phase 2 (Cancel WOs).
- The Action will be Read.
- In the spreadsheet_id field , paste the ID of your spreadsheet.
- Where to find the spreadsheet_id: Open your Google Sheet and look at the browser URL. The ID is the long string of characters found between /d/ and /edit.
Where to find the spreadsheet_id: Open your Google Sheet and look at the browser URL. The ID is the long string of characters found between /d/ and /edit.

- In the sheet field, enter 0 (to indicate that it will read the first tab of the sheet).
- In the Fields section, you must replicate exactly the column names from your Google Sheet. Add the following fields, ensuring the type is Text: folio user_code work_orders_status_cancel note
- folio
- user_code
- work_orders_status_cancel
- note
- Save the source configuration.
Save the source configuration.

#### Configure Target

- Click on the Target node.
Click on the Target node.

- In the Module field, select Fracttal.
- In Connection , choose the OAuth consumer that has the required permissions.
- In Action , search for and select cancel_work_orders_bulk .
- Save the target configuration.

#### Configure field mapping:

- Once the action is selected, click on the Configuration node.
- The Field Configuration screen will open. Here you must connect the Source data (Google Sheet) with the fields expected by the Target (Fracttal). Map the fields as follows:
- folio (Target) → folio (Source)
- user_code (Target) → user_code (Source)
- work_orders_status_cancel (Target) → work_orders_status_cancel (Source)
- note (Target) → note (Source)
- Save the mapping.
Save the mapping.

Save and enable the flow

- In the top-right corner, click Save .
- Enable the Enabled toggle in the top-left corner.

#### Step 9: Execute and verify the result

With the flow fully configured and enabled, you can now proceed with the mass cancellation.

- On the main flow screen, click the Run button.
On the main flow screen, click the Run button.

- To monitor progress, navigate to the following sections in the left menu of Fracttal Hub: Event Queue : You will see the flow status change from Queued to Processing and finally Completed. Execution History : Once completed, you will see a detailed log.
To monitor progress, navigate to the following sections in the left menu of Fracttal Hub:

- Event Queue : You will see the flow status change from Queued to Processing and finally Completed.
- Execution History : Once completed, you will see a detailed log.
A successful process will show Yes in the Extract, Transform, and Load columns, with a 200 message (success code).

### Final verification in Fracttal One

- Return to your Fracttal One instance, in the Work Orders list view.
- The WOs that were in your spreadsheet should no longer appear in the list, as their status has been changed to “Canceled.”
The WOs that were in your spreadsheet should no longer appear in the list, as their status has been changed to “Canceled.”
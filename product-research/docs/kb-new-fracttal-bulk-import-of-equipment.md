# [New Fracttal] Bulk Import of Equipment

- **Source URL:** https://help.fracttal.com/hc/en-us/articles/49423060852237--New-Fracttal-Bulk-Import-of-Equipment
- **Source Type:** Official Vendor
- **Format:** Zendesk Help Center API
- **Retrieved:** 2026-12-23

---

Fracttal's bulk import feature allows you to upload multiple pieces of equipment at once from an Excel file, instead of creating them one by one. For each import, you choose where the equipment will be placed within the asset tree and which file column corresponds to each Fracttal field.

## What should you prepare before importing?

Prepare a file with one row per piece of equipment and one column per data item. Keep these conditions in mind, which also appear in the importer's Help ( ? icon):

- Supported formats: .xlsx , .xlsm , .xlsb , and .ods .
- The first row contains the column headers.
- No column contains formulas.
- If you import the Priority column, use a number: 1 (Very High), 2 (High), 3 (Medium), 4 (Low), or 5 (Very Low).
- Dates must use the YYYY-MM-DD format (for example, 2026-11-02).
- Values that exceed the field's maximum length are truncated when saved.
The file must include at least one column with the Code and another with the Name of each piece of equipment, because both fields are required.

###### Importer help with the file requirements.

## How do you bulk import equipment?

- Go to Catalogs › Assets , select the By type view with the Equipment type, and open the options menu ( ⋮ ) next to the + Add button. Select Import .
Go to Catalogs › Assets , select the By type view with the Equipment type, and open the options menu ( ⋮ ) next to the + Add button. Select Import .

- The Import Equipment window opens. Drag the file into the box or click Drag or click to browse to select it.
- When the file is uploaded, New Fracttal indicates how many rows it detected (in the example, 20 rows detected ). Click the Belongs to selector to choose the location or parent equipment where the imported equipment will be placed.
- Search for the location or equipment by its name or code and select it from the list.
- If the equipment uses a custom form, click the second selector, below Belongs to , and choose the form from the Custom Form list. The fields from that form are added to the list of fields you can assign.

###### Selecting the custom form.

## How do you assign the file columns?

Under Relate each system field to a file column , New Fracttal displays each field with a selector. For each field, choose the file column that contains that data. Fields left as …Clear do not have a column assigned.

- First assign the Code and Name fields, which are required. While they do not have a column assigned, New Fracttal displays the messages The Code field is required and The Name field is required , and the Import button remains disabled.
- Image 7. Required Code and Name fields assigned.
- Assign the remaining fields included in the file. In the example, Manufacturer , Model , and Serial Number were assigned, followed further down by Type , Classification 1 , and Classification 2 .
- If you selected a custom form, scroll to the bottom of the list and assign its fields.
- When finished, click Import .
Fields assigned in the example:

| Field in New Fracttal | File column |
Field in New Fracttal

File column

| Code | Codigo |
Code

Codigo

| Name | Nombre |
Name

Nombre

| Manufacturer | Marca |
Manufacturer

Marca

| Model | Modelo |
Model

Modelo

| Serial Number | Numero de Serie |
Serial Number

Numero de Serie

| Type | Tipo |
Type

Tipo

| Classification 1 | Clasificacion 1 |
Classification 1

Clasificacion 1

| Classification 2 | Clasificacion 2 |
Classification 2

Clasificacion 2

You can also assign, among others, Barcode / NFC , Priority , Purchase Date , Average Daily Usage Hours , Visible to Everyone , Notes , Cost Center , Address , Technical Specialty , Vendor , Task Plan , Status , and Parent Code .

## What should you review before clicking Import?

Review the complete assignment before confirming the import:

- Belongs to: confirm that you selected the correct location or parent equipment.
- Custom form: if the equipment uses one, confirm that you selected it and assigned its fields.
- Columns set to …Clear: make sure that fields whose data is included in the file are not left as …Clear , such as Manufacturer or Serial Number .
- Data format: review the dates (YYYY-MM-DD) and priority (a number from 1 to 5).

## How do you verify the import?

Before importing, note the total number of pieces of equipment shown at the bottom of the list ( Showing 1–200 of … ). When finished, confirm that the total increased by the number of rows imported. Use the search bar or filters to review some of the imported equipment and confirm that its data was placed in the correct fields.

For more information about asset configuration, see the Assets article.
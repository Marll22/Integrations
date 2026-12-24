# [New Fracttal] Configuration | Work Orders

- **Source URL:** https://help.fracttal.com/hc/en-us/articles/49624726271885--New-Fracttal-Configuration-Work-Orders
- **Source Type:** Official Vendor
- **Format:** Zendesk Help Center API
- **Retrieved:** 2026-12-23

---

## Work Orders: Module Configuration

In the Work Orders module configuration in New Fracttal, you define the rules that affect the execution, validation, traceability, and consistency of work order (WOs) information, as well as the format of their numbering. This allows you to adapt the system to your organization's processes.

## How do you access the Work Orders configuration?

- Click your avatar (your username initials) in the upper-right corner and select Configuration .
- In the Sections panel, select Modules .
- In the Type selector, choose Work Orders .

## What options and permissions can you configure?

The Options and permissions tab lists the module options. The switch in blue indicates that the option is active; in gray, disabled. After changing an option, click Save in the upper-right corner.

The available options are as follows:

- Allow attachments to be added to Completed WOs: New Fracttal is auditable software, which means that a completed WO cannot be canceled or edited. When this option is active, you can add attachments (notes, links, or files) to completed WOs.
- Allow WOs with pending material requisitions to be completed/canceled: By default, a WO with pending material requisitions (material that has not yet been issued from the warehouse) cannot be completed or canceled. When this option is active, you can do so even if the warehouse has not delivered the material.
- Set the end date of the assets' out-of-service period to the task completion date (by default, it is the WO completion date): By default, the out-of-service period ends on the date the WO linked to the task is completed. When this option is active, it ends on the task completion date.
- Allow assigned human resources to be responsible for the WO (Multiple responsible users): When this option is active, any user with a technical (or limited technical) profile added as a human resource in a WO can view the WOs in which they participate. If it is disabled, the technician can only view the WOs for which they are listed as responsible.
- Allow editing the actual quantity used with pending material requisitions: The actual quantity used for inventory resources is set according to the issue recorded in the warehouse. When this option is active, you can edit this field within the WO.
- Allow the WO to be rated while it is under review: Allows a WO that is under review to be rated. If it is disabled, the WO is rated only when it changes from in progress to under review .
- Filter human resources according to the selected profile (Within a task): When you choose a human resource profile within a task, the list of human resources displays only those who have that profile in the regular hourly rate field.
- Allow triggers to be updated with active WOs: Allows you to modify task triggers even when their WOs are in progress or under review.
- Require failure catalog completion: When active, you must record the failure catalogs before completing the WO. When disabled, you can complete it without filling them out.
- Allow automatic WO generation to be triggered by the scheduled date: The system generates the WO using the scheduled date, according to the permission enabled for each user or company, and the Generate Work Order with: action follows this configuration.
- Require signatures on Compliance and Safety forms: Requires users to electronically sign forms before completing any action or process.
- Allow advanced WO cancellation options: When canceling a WO, you can choose to cancel it only, cancel it and automatically reschedule the tasks according to the plan frequency, or cancel it and generate a new WO with manually defined execution dates.
- Analyze compliance without a monthly restriction: The compliance chart for planned tasks is analyzed by date range, without the monthly limitation, taking into account planned tasks, tasks scheduled in WOs, and completed tasks.
- Enable execution time categorization: Records the execution times for each WO task in separate blocks, with each one classified according to the type of activity performed (for example, work or travel). This allows you to see how the time for each task is distributed, and these categorized times provide data for WO performance reports. When activated, categorization is available to all users who execute tasks.
- Automatically generate the link to share all WOs: Automatically generates a link to share each WO.
- Restrict simultaneous time entries for multiple tasks: Prevents a human resource from working on tasks from different WOs at the same time. The system validates both task starts and manual time entries to prevent overlaps.
- Assign dependent auxiliary catalogs: Dynamically filters the options in auxiliary catalogs according to what you select at the previous level, preventing incoherent combinations. In an unplanned task with a failure, it displays only the causes and detection methods related to the selected failure; if you change a previous selection, the dependencies already assigned are removed. In tasks, when you select the task type, only the dependent classifications are displayed. Relationships between values are defined in Configuration › Auxiliary Catalogs .
- Ask whether to replicate a subtask response to equivalent subtasks for other assets in the same work order: When you respond to a subtask, the system asks whether you want to copy that response to the equivalent subtasks for the other assets in the same WO.

# How do you customize work order IDs?

In the Work order ID tab, you define the prefix, suffix, and numbering sequence for WOs, either globally or by location.

- Open the Work order ID tab.
- Under Global configuration (default) , complete Prefix , Sequence , and Suffix .
- To give a location its own numbering, click Add configuration by location . Location-based configurations take priority over the global configuration.
- Search for and select the location.
- In the confirmation window, complete Prefix and Suffix , select the WO Format if applicable, and click Add .
- Click Save in the upper-right corner to apply the changes.
Click Save in the upper-right corner to apply the changes.
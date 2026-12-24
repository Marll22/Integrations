# How to Edit and Complete a Work Order?

- **Source URL:** https://help.fracttal.com/hc/en-us/articles/24891461518861-How-to-Edit-and-Complete-a-Work-Order
- **Source Type:** Official Vendor
- **Format:** Zendesk Help Center API
- **Retrieved:** 2026-12-23

---

To edit or complete a Work Order (WO), you can access any of the views associated with the Work Orders module (Kanban view, Timeline, and List). In this case, once the WO is generated, you simply need to click on the respective WO (or task, if in List view) to initiate the editing process.

# For the Kanban view:

By selecting a WO and clicking on it, a new window will be opened, displaying general information about the WO, along with the tasks included in that specific WO.

Let's identify the various options available in this view once we've clicked on a task in progress

- Assigned Technician Name: This section displays the name of the technician responsible for the Work Order (WO).
- Scheduled Date: Shows the planned date for task execution. To start and complete the WO, you need to click on the desired task.
- Estimated Total Duration: Represents the estimated downtime of the asset. In the case of multiple tasks with specific durations (e.g., 20 minutes each), the system sums these times, providing a cumulative total (e.g., 40 minutes).
- Work Order Consecutive with Prefix and Suffix: This shows the unique consecutive number of the WO, along with its configured prefix and suffix. This information specifically identifies the WO within the system.
- Save Button: Allows you to save any changes made to the WO.
- Actual Execution Time: Reflects the actual time spent by the technician to execute the task.
- Notes: This space allows comments to be added for immediate viewing.
- Asset Visualization: Through this icon, you can access information about the asset being intervened or that is being intervened.
- Activity Type: Displays the type of activity to be carried out.
- Task Information: Provides details such as task type, classification 1 and 2, request number (if applicable), scheduled date, and estimated duration.
- Resources: Indicates the amount of resources that will be or have been used in the WO.
- Attachments: Displays the number of files attached to the WO.
- Status: Indicates the progress level of the task in execution.

### Note:

It's important to consider that each task is independent and has its own execution times, even if there are multiple tasks within the same Work Order (WO). This approach allows for individual traceability for each task in terms of time and resources used.

After entering the task, the system will open a window where each of the necessary requirements to execute the task can be completed. Below is a brief description of each editable field:

- Task: This section contains fundamental information about the task, including Type, Priority, and Classifications. It also provides insights into Timings (start and end times, execution time, etc.), along with details about the associated Trigger type.
Task: This section contains fundamental information about the task, including Type, Priority, and Classifications. It also provides insights into Timings (start and end times, execution time, etc.), along with details about the associated Trigger type.

- Sub tasks : In this tab, all steps or checklists essential for task completion are outlined. It serves as a comprehensive guide to ensure each aspect of the task is addressed thoroughly.
Sub tasks : In this tab, all steps or checklists essential for task completion are outlined. It serves as a comprehensive guide to ensure each aspect of the task is addressed thoroughly.

- Resources : Here, various resources, including Human Resources, Inventories, Services, etc., crucial for task execution and fulfillment, can be added and managed efficiently.
Resources : Here, various resources, including Human Resources, Inventories, Services, etc., crucial for task execution and fulfillment, can be added and managed efficiently.

- Attachments: This section allows users to view attachments from a task plan. Additionally, it provides the capability to add new attachments, serving as evidence linked to the execution of the task.
Attachments: This section allows users to view attachments from a task plan. Additionally, it provides the capability to add new attachments, serving as evidence linked to the execution of the task.

Upon entering the "General" tab, the initial step is to commence the activity by clicking the "Start" button. This action triggers the recording of execution times, marking the official start of the task

Upon initiating the task, the following options will be activated:

- Stop: This option corresponds to completing the task once all required fields are filled out, marking the task as concluded.
Stop: This option corresponds to completing the task once all required fields are filled out, marking the task as concluded.

- Pause: This option allows recording effective working time, excluding intermediate breaks during task execution. Upon initiating a pause, a registration window will open, where the reason for the pause should be identified, along with a brief descriptive note. The activity can be resumed by clicking on the "Resume" option, and records associated with pauses can be viewed in the "Records" option.
Pause: This option allows recording effective working time, excluding intermediate breaks during task execution. Upon initiating a pause, a registration window will open, where the reason for the pause should be identified, along with a brief descriptive note. The activity can be resumed by clicking on the "Resume" option, and records associated with pauses can be viewed in the "Records" option.

​ Note: If there is a need to manually record time (without using the start and pause timer), you can access the "Records" button by following these steps:

To add resources, navigate to the "Resources" tab and click on the add symbol located in the bottom right corner of the window.

To add resources, navigate to the "Resources" tab and click on the add symbol located in the bottom right corner of the window.

- Inventory: Corresponds to resources (Tools, Spare Parts, and Supplies) sourced from a warehouse that are necessary for task execution.
Inventory: Corresponds to resources (Tools, Spare Parts, and Supplies) sourced from a warehouse that are necessary for task execution.

- Inhouse Personnel: Corresponds to man-hours that are intended to be accounted for in the Work Order (WO).
Inhouse Personnel: Corresponds to man-hours that are intended to be accounted for in the Work Order (WO).

- Services: Corresponds to costs associated with external services provided by third parties registered in the platform (third-party module).
Services: Corresponds to costs associated with external services provided by third parties registered in the platform (third-party module).

- Inventory (No Cataloged): Corresponds to inventory-type resources that do not originate from a warehouse and thus are not registered in the platform.
Inventory (No Cataloged): Corresponds to inventory-type resources that do not originate from a warehouse and thus are not registered in the platform.

- Service (No Cataloged): Corresponds to services associated with an external entity not registered in the platform as a third party.
Service (No Cataloged): Corresponds to services associated with an external entity not registered in the platform as a third party.

After selecting the resource type, it is necessary to fill in the remaining information, as illustrated in the image.

In the previous example, when choosing the inventory option, another category named "Tools/Spare Parts and Supplies" becomes available. This is because, based on the inventory registered in Fracttal One, a specific selection of the necessary items will be made.

Note: All costs associated with cataloged inventories and services come directly from the Warehouses and Third-Party modules.

It is important to mention that when adding an inventory-type resource, a material requisition is automatically generated (both in the Work Order and in the Materials Requisition submodule in warehouses). This requisition serves as a validation document, ensuring that the material order originates from a work order.

Once the material has been delivered, the technician completing the Work Order (WO) must verify the actual quantity used. In the event of excess material, a return entry should be made to the warehouse to account for the surplus as a return.

Regarding the "Attachments" tab, its functionality is analogous. To view attachments associated with the task plan, simply navigate to this tab.

However, to add a new attachment, click on the "Add" link located at the bottom of the window. Then, select the type of attachment you wish to add.

Attachment Types:

- Note: A text field where any notes related to the task can be added.
Note: A text field where any notes related to the task can be added.

- Link: A text field where a hyperlink can be added.
Link: A text field where a hyperlink can be added.

- File: A field where files such as documents, images, etc., can be attached.
File: A field where files such as documents, images, etc., can be attached.

Finally, once the edits have been made and the information has been completed in each of the 4 tabs of the Work Order (Task, Subtasks, Resources, Attachments), simply click on the save option and then on the stop option to record the end of the task.

# Complete a Work Order in Calendar View:

Upon entering the Calendar View tab, simply click on the respective Work Order (WO), and it redirects you to the work order. Follow the same steps outlined at the beginning of this article.

What types of files can I upload to Fracttal One?
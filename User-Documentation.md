The task management application is a console based system that allows user to create, view, update, prioritize and delete tasks. It stores tasks data in a file.


Existing features:

The application starts with displaying reminder dashboard and a menu with options to Create Task, View Task, Review Performance and Exit

<img width="481" height="348" alt="image" src="https://github.com/user-attachments/assets/62ccbd88-6a9d-4da6-b07d-a897f0c15010" />

(Iteration 1) 

### 1) Create Task [FR1] : This feature allows the user to add new task to the list.

Navigation Path:
* Start from the Main Menu
* Select the "Create Task" option
* The system will prompt the user to enter task details
* The user can then enter the required task details to create a new task


Inputs Required:
* Task Name (Text Input, required)
* Task Description (Text Input, required)
* Deadline(Date) (Text Input, required)
* Priority(Dropdown: None/High/Medium/Low)
* Category(Dropdown: None/Work/Personal/Errand)
* Start Time
* End Time
* Status(Dropdown: None/ To Do/In Progress/ Completed)

<img width="383" height="196" alt="image" src="https://github.com/user-attachments/assets/cfb7c0f6-fb7a-414b-ace0-9f458ed7b04f" />

<img width="153" height="101" alt="image" src="https://github.com/user-attachments/assets/c5069ae2-750d-4298-93fc-f20f1cd9cd00" />

<img width="188" height="98" alt="image" src="https://github.com/user-attachments/assets/2c28f9b8-f337-40ec-bb0b-f1ca732f65d3" />

<img width="178" height="100" alt="image" src="https://github.com/user-attachments/assets/86bd7f47-0cdb-410d-8e4f-32a6826d35b3" />


Validation Rules:
* Task Name and Task Description must NOT contain the "|" symbol
<img width="197" height="36" alt="image" src="https://github.com/user-attachments/assets/586b4cb0-9f11-41b0-9725-f805afc71f78" />

<img width="320" height="34" alt="image" src="https://github.com/user-attachments/assets/5a19cc5e-3b81-43cb-b4d6-9826ffebccd9" />


*  DeadLine must be greater than or equal to today’s date.
<img width="207" height="36" alt="image" src="https://github.com/user-attachments/assets/99370947-43d6-4aac-b283-d1abf9abfd64" />

<img width="148" height="33" alt="image" src="https://github.com/user-attachments/assets/d4ff0d0c-d6fc-42d8-985b-fade5146e436" />

<img width="140" height="33" alt="image" src="https://github.com/user-attachments/assets/47a651cd-a8d9-40ca-81ec-06f111e31043" />

Flow Control:
* After creating a task the user is prompted:  "Do you want to continue?". 
* The user can continue creating tasks by:

          1)Pressing "Enter" or
          2)Entering "y/Y"   
* If user chooses to not continue by entering "n / N" the application will go back to Main menu.
* Any other input will throw an error message and prompt user to enter valid input.

<img width="304" height="36" alt="image" src="https://github.com/user-attachments/assets/9498cb8d-8d66-48a8-bac6-2df1a433a392" />


### 2) Update Task [FR2] : This feature helps user to update existing task details.


Navigation Path:
* Start from the Main Menu
* Select the "View Task" option
* The system will display existing list of tasks

* The user will prompted to enter a task id
* Once the task id is entered, the system will validate the input
* If the id is invalid, an error message is displayed and the user will be prompted with a confirmation message: "Do you want to continue managing tasks?"
* If the id is valid, a sub menu will be displayed with the following options
    - Update Task
    - Delete Task
    - Set Priority
    - Set Category
    - Schedule Time Block
    - Track Time 
    - Exit
* The user must select the "Update Task" option from the submenu to proceed with updating the task details

<img width="952" height="325" alt="image" src="https://github.com/user-attachments/assets/b4894da7-2e3d-478a-adf8-413664460616" />


Inputs

- Task Name (Text Input – displayed with current value, optional to update)
- Task Description (Text Input – displayed with current value, optional to update)
- Deadline (Date Input – displayed with current value, optional to update)
- Priority (Dropdown: None / High / Medium / Low – displayed with current value, optional to update)
- Category (Dropdown: None / Work / Personal / Errand – displayed with current value, optional to update)
- Start Time (Displayed with current value, optional to update)
- End Time (Displayed with current value, optional to update)
- Status (Dropdown: None / To Do / In Progress / Completed – displayed with current value, optional to update)

<img width="537" height="152" alt="image" src="https://github.com/user-attachments/assets/c3c63bd6-3863-4539-8639-8d66e93e27f5" />

Validation Rules:
* Task Name and Task Description must NOT contain the "|" symbol
*  DeadLine must be greater than or equal to today’s date.

Flow Control
- After successfully updating a task, the user will be prompted with a confirmation message: "Do you want to continue managing tasks?"
- The user can choose to continue by entering "y / Y" or pressing "Enter". The system will then prompt the user to enter a task ID.
- If the user enters "n / N", the system will return to the "Main Menu"
- Any other input will display an "error message" and prompt the user to enter a valid response

### 3) Delete Task [FR3] : This feature helps user to delete existing task.


Navigation Path:
* Start from the Main Menu
* Select the "View Task" option
* The system will display existing list of tasks

* The user will prompted to enter a task id
* Once the task id is entered, the system will validate the input
* If the id is invalid, an error message is displayed and the user will be prompted with a confirmation message: "Do you want to continue managing tasks?"
* If the id is valid, a submenu will be displayed with the following options
    - Update Task
    - Delete Task
    - Set Priority
    - Set Category
    - Schedule Time Block
    - Track Time 
    - Exit
* The user must select the "Delete Task" option from the submenu to proceed with deleting the task.

<img width="1032" height="330" alt="image" src="https://github.com/user-attachments/assets/9ad706ea-860c-42bf-9bf4-66e5dd92285a" />

* The user will be prompted with a confirmation message: "Do you want to delete?"
* The user can choose to continue by entering "y / Y" or pressing "Enter", which will delete the task from list after confirmation

<img width="269" height="28" alt="image" src="https://github.com/user-attachments/assets/ee5826b9-ca7f-45df-aff4-88dc650f3361" />

* If the user enters "n / N", the deletion will be cancelled.
* After cancellation the user will be prompted with a confirmation message: "Do you want to continue managing tasks?" 
<img width="376" height="35" alt="image" src="https://github.com/user-attachments/assets/dffb36e8-c462-48fc-9ba0-4aeb1fef4d25" />


Flow Control
- After successfully deleting a task, the user will be prompted with a confirmation message: "Do you want to continue managing tasks?"
- The user can choose to continue by entering "y / Y" or pressing "Enter". The system will then prompt the user to enter a task ID.
- If the user enters "n / N", the system will return to the "Main Menu"
- Any other input will display an "error message" and prompt the user to enter a valid response


### 4) Set Priority [FR4] :** This feature helps user to set priority for the selected task.


Navigation Path:
* Start from the Main Menu
* Select the "View Task" option
* The system will display existing list of tasks

* The user will prompted to enter a task id
* Once the task id is entered, the system will validate the input
* If the id is invalid, an error message is displayed and the user will be prompted with a confirmation message: "Do you want to continue managing tasks?"
* If the id valid, a submenu will be displayed with the following options
    - Update Task
    - Delete Task
    - Set Priority
    - Set Category
    - Schedule Time Block
    - Track Time 
    - Exit
* The user must select the "Set Priority" option from the submenu to proceed..

<img width="972" height="311" alt="image" src="https://github.com/user-attachments/assets/d6e61585-8a82-4641-908c-88130894a6a8" />


* The current priority value will be display.
* The user will also be prompted to select a new priority from "High/Medium/Low".

<img width="240" height="112" alt="image" src="https://github.com/user-attachments/assets/af8f734d-ae72-44fe-b740-e364b89cfa0b" />

* After selecting the priority a success message will be displayed confirming the update

<img width="191" height="32" alt="image" src="https://github.com/user-attachments/assets/d62aebed-cf55-4f75-b4fc-f8af3f35b5dd" />



Flow Control
- After successfully setting the priority, the user will be prompted with a confirmation message: "Do you want to continue managing tasks?"
- The user can choose to continue by entering "y / Y" or pressing "Enter". The system will then prompt the user to enter a task ID.
- If the user enters "n / N", the system will return to the "Main Menu"
- Any other input will display an "error message" and prompt the user to enter a valid response.

### 5) Set Category[FR5] :** This feature helps user to set category for the selected task.


Navigation Path:
* Start from the Main Menu
* Select the "View Task" option
* The system will display existing list of tasks

* The user will prompted to enter a task id
* Once the task id is entered, the system will validate the input
* If the id is invalid, an error message is displayed and the user will be prompted with a confirmation message: "Do you want to continue managing tasks?
* If the id is valid, a submenu will be displayed with the following options
    - Update Task
    - Delete Task
    - Set Priority
    - Set Category
    - Schedule Time Block
    - Track Time 
    - Exit
* The user must select the "Set Category" option from the submenu to proceed..

<img width="967" height="302" alt="image" src="https://github.com/user-attachments/assets/081498fe-d70c-4a01-97d5-94fa32efcc5a" />


* The current category value will be display.
* The user will also be prompted to select a new category from "Work/Errand/Personal".

<img width="238" height="108" alt="image" src="https://github.com/user-attachments/assets/f3539d62-2535-4d19-bdfe-e91fbebf36ee" />

* After selecting the category a success message will be displayed confirming the update

<img width="192" height="33" alt="image" src="https://github.com/user-attachments/assets/ba50ad8d-b1d6-4ad9-80c6-cb9687f43173" />


Flow Control
- After successfully setting the category, the user will be prompted with a confirmation message: "Do you want to continue managing tasks?"
- The user can choose to continue by entering "y / Y" or pressing "Enter". The system will then prompt the user to enter a task ID.
- If the user enters "n / N", the system will return to the "Main Menu"
- Any other input will display an "error message" and prompt the user to enter a valid response.

(Iteration 2)

### 6) Task Reminder Dashboard [FR7]:** This feature help user to set reminder for the upcoming deadlines. It shows the list tasks that are due till tomorrow.


Navigation Path:
* Reminder dashboard is the first screen that is getting displayed when the application starts.
<img width="431" height="198" alt="image" src="https://github.com/user-attachments/assets/cafc5602-4046-4abb-9e3a-4e1d84bb02f5" />

Flow Control
- Main menu will be displayed below the reminder dashboard.


### 7) Time Tracking dashboard [FR8]:** This feature help user to view the time spent on each task.


Navigation Path:
* Select "Time Tracker" option from main menu.
<img width="746" height="289" alt="image" src="https://github.com/user-attachments/assets/cd0c1705-5f12-4063-93f2-e4c89a3568a9" />


Flow Control
- Main menu will be displayed below the time tracker dashboard.

### 8) Daily Status Update[FR9]:** This feature helps user to get the information on the status of every task. It also allows the user to change the status of a task.

Daily Status Update dashboard gives task information such as task id, task name, description, deadline, priority, status.

Navigation Path:
* Select "Daily Status Update" option from main menu.

<img width="749" height="283" alt="image" src="https://github.com/user-attachments/assets/432b1c52-2ec2-4501-a09a-4574d1cdfd9f" />

<img width="221" height="72" alt="image" src="https://github.com/user-attachments/assets/57376946-668d-4a6b-adb3-284556f9e0bc" />

Flow Control
- Main menu will be displayed below daily status update dashboard.
### 9) Review the status of tasks [FR10]:** This feature gives the review and report on task based on its status.

Navigation Path:
* Select "Review Performance" option from main menu.

<img width="397" height="369" alt="image" src="https://github.com/user-attachments/assets/23e88f8a-caed-44ae-97cf-903ce9c9bd48" />

Flow Control
- Main menu will be displayed below daily status update dashboard.

(Iteration 3)

### 10) Analyze the daily productivity report [FR11]:** This feature gives the review and report on productivity on daily basis

Navigation Path:
* Select "Review Performance" option from main menu.

<img width="569" height="652" alt="image" src="https://github.com/user-attachments/assets/2feab0aa-0fea-45d2-9e10-c2c2d8674a08" />


Flow Control
- Main menu will be displayed below daily status update dashboard.

### 11) Schedule Time block[FR6]:** This feature let user add/update start time and end time and show the estimated time.

Navigation Path:
* Start from the Main Menu
* Select the "View Task" option
* The system will display existing list of tasks

* The user will prompted to enter a task id
* Once the task id is entered, the system will validate the input
* If the id is invalid, an error message is displayed and the user will be prompted with a confirmation message: "Do you want to continue managing tasks?
* If the id is valid, a submenu will be displayed with the following options
    - Update Task
    - Delete Task
    - Set Priority
    - Set Category
    - Schedule Time Block
    - Track Time 
    - Exit
* The user must select the "Schedule Time Block" option from the submenu to proceed.
<img width="1488" height="342" alt="image" src="https://github.com/user-attachments/assets/af52c115-9f1d-472a-8d06-5985be6ec2d7" />

Inputs
Start Time (Displayed with current value, optional to update)
End Time (Displayed with current value, optional to update)

<img width="1019" height="267" alt="image" src="https://github.com/user-attachments/assets/9076d831-a4ae-4e02-9bd4-219ea8a6c3eb" />

Validation Rules:
* End Time should be greater than Start Time

Flow Control
- After successfully scheduling the time block, the user will be prompted with a confirmation message: "Do you want to continue managing tasks?"
- The user can choose to continue by entering "y / Y" or pressing "Enter". The system will then prompt the user to enter a task ID.
- If the user enters "n / N", the system will return to the "Main Menu"
- Any other input will display an "error message" and prompt the user to enter a valid response


**Add User** :
If user is accessing the application for the first, user will be prompted to enter name. The name will be stored in "users.txt" file from which we can access the data next.

<img width="239" height="75" alt="image" src="https://github.com/user-attachments/assets/b96f6a95-d8b8-42a8-afea-e42d078d04ef" />



<img width="507" height="468" alt="image" src="https://github.com/user-attachments/assets/a33b6963-1af0-4011-b288-47340dbc3749" />
















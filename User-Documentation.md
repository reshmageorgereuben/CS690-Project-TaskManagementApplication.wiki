The task management application is a console based system that allows user to create, view, update, prioritize and delete tasks. It stores tasks data in a file.


Existing features:

The application starts with displaying menu with options to Create Task, View Task, Review Performance and Exit

<img width="361" height="168" alt="image" src="https://github.com/user-attachments/assets/287a6b15-5a38-46a4-b7b4-6b8709c56332" />


(Iteration 1) 

**1) Create Task [FR1] :** This feature allows the user to add new task to the list.

Navigation Path:
* Start from the Main Menu
* Select the "Create Task" option
* The system will prompt the user to enter task details
* The user can then enter the required task details to create a new task


Inputs Required:
* Task Name (Text Input)
* Task Description (Text Input)
* Deadline(Date) (Text Input)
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
* If user choose to discontinue by entering "n / N" the application will go back to Main menu.
* Any other input will throw an error message and prompt user to enter valid input.

<img width="304" height="36" alt="image" src="https://github.com/user-attachments/assets/9498cb8d-8d66-48a8-bac6-2df1a433a392" />


**2) Update Task [FR2] :** This feature helps user to update existing task details.


Navigation Path:
* Start from the Main Menu
* Select the "View Task" option
* The system will prompt the user to enter task details
* The user can then enter the required task details to create a new task









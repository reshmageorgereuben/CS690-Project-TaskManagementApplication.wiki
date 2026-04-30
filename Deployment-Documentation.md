Task Management Application

1. Overview
This document explains how to download, set up and run Task Management Console Application. The application is built using C# and .NET and runs in a terminal.

2. Prerequisites

Before using the application, ensure the following are installed:

* .NET SDK installed (version 8.0 or above recommended)
* Command line access (Terminal / PowerShell / Command Prompt)

### How to Download the Application

1. Navigate to GitHub link : [Release Link](https://github.com/reshmageorgereuben/CS690-Project-TaskManagementApplication/releases/tag/v1.0.0)
2. Click on _TaskManagementApplication.zip_ link
3. Extract the downloaded file to your local system


### How to Run the Application:

Step 1: Open a terminal inside the project folder.
Step 2: Run the application `dotnet .\TaskManagementApplication.dll`

5. How to Use the Application

Once the application starts, a console menu will appear.

Main Menu :
* Create Task
* View Task
* Review Performance
* Exit

6. Data Storage
All tasks are stored in a local file:
`tasks-list.txt`

Important Notes:
The file is automatically created on first run
Data is stored in a pipe-separated format (|)
No database setup is required

7. Example Usage Flow
* Run the application using `dotnet .\TaskManagementApplication.dll`
* Choose an "Create Task" option from the menu
* Enter task details when prompted
* Data is saved automatically
* Exit the application when finished

8. Troubleshooting
* If your are getting "dotnet command not found" try installing .NET SDK and restart terminal
* If application does not start run
     `dotnet build`
     ` dotnet run`
* If your file is  not updating, ensure you have write permissions in the project folder


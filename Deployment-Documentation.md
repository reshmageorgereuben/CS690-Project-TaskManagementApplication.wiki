Task Management Application

### 1. Overview
This document explains how to download, set up and run Task Management Console Application. The application is built using C# and .NET and runs in a terminal.

### 2. Prerequisites
Before using the application, ensure the following are installed:
* .NET installed (version 10.0 or above recommended)
* Command line access (Terminal / PowerShell / Command Prompt)

### 3. How to Download the Application

- Navigate to GitHub link : [Release Link](https://github.com/reshmageorgereuben/CS690-Project-TaskManagementApplication/releases)
- Click on _TaskManagementApplication.zip_ link
- Extract the downloaded file to your local system


### 4. How to Run the Application:

- Step 1: Open a terminal inside the project folder by right clicking anywhere in the directory and selecting the option open terminal.
- Step 2: To run the application use the following command `dotnet .\TaskManagementApplication.dll`

### 5. How to Use the Application

Once the application starts, a console menu will appear.

Main Menu :
* Create Task
* View Task
* Review Performance
* Exit

### 6. Data Storage
All tasks are stored in a local file:
`tasks-list.txt`

Important Notes:
The file is automatically created on first run
Data is stored in a pipe-separated format (|)
No database setup is required

### 7. Example Usage Flow
* Run the application using `dotnet .\TaskManagementApplication.dll`
* Choose "Create Task" option from the menu
* Enter task details when prompted
* Data is saved automatically
* Exit the application when finished

### 8. Troubleshooting
* If your are getting "dotnet command not found" try installing .NET and restart terminal
* If your file is  not updating, ensure you have write permissions in the project folder


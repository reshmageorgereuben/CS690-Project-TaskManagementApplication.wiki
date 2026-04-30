Task Management Application

1. Overview
This document explains how to download, set up and run Task Management Console Application. The application is built using C# and .NET and runs in a terminal.

2. Prerequisites

Before using the application, ensure the following are installed:

* NET SDK (latest version recommended)
* Git (to clone the repository)
* GitHub Codespaces or Visual Studio Code (optional but recommended)

3. How to Download the Application

Option 1: Clone from GitHub
* Run the following command in terminal:

`git clone <repository-url>`

* Then navigate into the project folder:

`cd TaskManagementApplication`

Option 2: Download ZIP
* Go to the GitHub repository
* Click Code → Download ZIP
* Extract the ZIP file
* Open the folder in VS Code or Codespaces


4. How to Run the Application:

Step 1: Open Terminal
Open a terminal inside the project folder.

Step 2: Restore Dependencies
`dotnet restore`

Step 3: Build the Application
`dotnet build`

Step 4: Run the Application
`dotnet run`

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
* Run the application using dotnet run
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


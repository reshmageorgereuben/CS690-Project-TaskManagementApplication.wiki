### Scenario: A Day in the Life of Anika

Morning 
Anika sits at her desk, staring at a long to-do list scribbled on a sticky note. “Where do I even start?” she wonders, overwhelmed by the mix of work, errands, and personal tasks. She decides to tackle the easiest ones first but realizes she’s not addressing her priorities. 

Late Morning 
During a meeting, her boss asks if she’s completed a report that was due last week. Anika scrambles to find it in her planner but realizes she forgot to schedule time for it. “If I could organize tasks by deadlines, this wouldn’t keep happening,” she mutters. 

Lunch 
At lunch, Anika overhears a colleague talking about their productivity system. “I break my day into focused time blocks for specific tasks,” they say. Anika nods, thinking it sounds like a good idea, but she doesn’t know how to implement it herself. 

Afternoon 
Anika spends most of the afternoon responding to emails and attending meetings. By the end of the day, she feels like she’s been busy but hasn’t accomplished anything important. “I wish I could track how I’m spending my time,” she thinks. 

Evening 
As Anika reviews her day, she feels frustrated by the lack of progress on her big goals. “If I could plan better and focus on what matters most, I’d feel more accomplished,” she resolves. 


### Business Requirement:
To help Anika to plan, organize and prioritize her daily tasks so that she can meet her deadlines and improve productivity.

### Use Cases:
1) UC1: Create, Update and Delete tasks (High Priority)
  * [FR1 : Create tasks when a new task is assigned](https://github.com/reshmageorgereuben/CS690-Project-TaskManagementApplication/issues/1) (High Priority)
  * [FR2: : Update tasks when any progress happens](https://github.com/reshmageorgereuben/CS690-Project-TaskManagementApplication/issues/2) (High Priority)
  * [FR3: Once tasks are completed delete from the list](https://github.com/reshmageorgereuben/CS690-Project-TaskManagementApplication/issues/3) (Medium Priority)
	
2) UC2: Prioritize tasks (High Priority)
  * [FR4: Categorize tasks](https://github.com/reshmageorgereuben/CS690-Project-TaskManagementApplication/issues/4) (Medium Priority)
  * [FR5: Assign priority as High, Medium, Low](https://github.com/reshmageorgereuben/CS690-Project-TaskManagementApplication/issues/5) (High Priority)

3) UC3: Assign time blocks to the tasks based on deadline (Medium Priority)
  * [FR6: Schedule tasks by time blocks](https://github.com/reshmageorgereuben/CS690-Project-TaskManagementApplication/issues/6) (Medium Priority)
  * [FR7: Set a reminder for deadlines ](https://github.com/reshmageorgereuben/CS690-Project-TaskManagementApplication/issues/7) (Low Priority)	

4) UC4: Track time spent on each task and update status (Medium Priority)
  * [FR8: Track time of each task](https://github.com/reshmageorgereuben/CS690-Project-TaskManagementApplication/issues/8) (Medium Priority)
  * [FR9: Update status daily](https://github.com/reshmageorgereuben/CS690-Project-TaskManagementApplication/issues/9) (High Priority)

5) UC5: Review daily performance (Low Priority)
  * [FR10: Review the status of tasks](https://github.com/reshmageorgereuben/CS690-Project-TaskManagementApplication/issues/10) (Medium Priority)
  * [FR11: Analyze the daily productivity report](https://github.com/reshmageorgereuben/CS690-Project-TaskManagementApplication/issues/11) (Low Priority)


### Non Functional Requirements:
* [NFR1: The system should be simple so that user can use it without any additional training](https://github.com/reshmageorgereuben/CS690-Project-TaskManagementApplication/issues/12)(High Priority)
* [NFR2: The system should be available whenever the user needs to access and manage tasks](https://github.com/reshmageorgereuben/CS690-Project-TaskManagementApplication/issues/13) (Medium Priority)


### Constraints:
* The UI of the system will be console-based.
* The application must use dotnet latest version (10 currently)


### Prototype:
[View Prototype](https://github.com/reshmageorgereuben/CS690-Project-TaskManagementApplication/wiki/Protoype)

### Prioritization:

Use Cases:

UC1: Create, Update and Delete tasks (High Priority) -  Assign high priority because this use case is the core functionality with which we can create and manage tasks
* FR1: Create tasks when a new task is assigned (High Priority)  - Assigning high priority because the task should be created to manage or track the task.
* FR2: Update tasks when any progress happens (High Priority) - Assigning High priority because the task should be updated consistently to track the progress accurately
* FR3: Once tasks are completed delete from the list (Medium Priority) - Assigning priority as medium because even if the delete functionality does not exist, we can track the completed tasks by changing its status

UC2: Prioritize tasks (High Priority) - Assigning high priority as the prioritization helps in managing tasks
* FR4: Categorize tasks (Medium Priority) - Assigning as medium priority as the categorizing the task help in organizing the tasks but it does not needs to a core functionality
* FR5: Assign priority as High, Medium, Low (High Priority) - Assigning high priority as the prioritization of tasks are crucial for management of the task

UC3: Assign time blocks to the tasks based on deadline (Medium Priority) - Assigning medium priority because scheduling helps in improving efficient but it is not needed for the basic functionality of the system
* FR6: Schedule tasks by time blocks (Medium Priority) - Assigning medium priority as it is not that crucial for basic task management
* FR7: Set a reminder for deadlines (Low Priority) - Assigning low priority as setting reminder help in meeting the deadline but it is not necessary for basic operations
	
UC4: Track time spent on each task and update status - Assigning medium priority because tracking the task helps in improving efficient but even without it system can work.
* FR8: Track time of each task (Medium Priority) - Assigning medium priority as it helps in improving productivity but it not necessary for basic operation
* FR9: Update status daily (High Priority) - Assigning high priority as it is essential for tracking progress

UC5: Review daily performance (Low Priority) -  Assigning low priority because reviewing helps in analysis productivity but not need for basic task management operation 
* FR10: Review the status of tasks (Medium Priority) - Assigning medium priority as it not essential for core functionality
* FR11: Analyze the daily productivity report (Low Priority) - Assigning low priority as not required for core functionality. It can be considered additional feature.

Non Functional Requirements:
* NFR1: Usability -> Anika struggles with organization, so the system should be simple so that she can use it without any additional training (High Priority) - Assigning High Priority because the system should be a simple to help user to organize tasks efficiently
* NFR2: Availability-> The system should be available whenever user needs to access and manage tasks. (Medium Priority) -Assigning Medium Priority as the application is console based and used based by a single user, the downtime would be occasional.





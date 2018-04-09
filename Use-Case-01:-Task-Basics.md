

| UC 01.01.01       | RequestorNewCreateTask           |
| -------------     |:---------------------------------|
| Related User Story        | US: 01.01.01                    |
| Participating Actors          | A task Requester                          |
| Goal     | Enables user to create a new task                          |
| Trigger     | User click new task button   |
| PreConditions     | 1. The task requester is able to provide a title, a brief<br> description and an initial status for the task|
|                   | 2. The task requester is online
| PostConditions     | 1. New task is created and information is stored                          |
|| 2. A success message displayed|
| Basic Flow     | 1. The system provides blanks for user to fill information                          |
|| 2. The task requester fill all blanks with corresponding information|
|| 4. The task requester click the create new task button to create new task|
|| 5. The system display a success message telling user<br> task is successfully generated|
|| 6. The task requester is forced to go back to main page|
| Constraints     | 1. Task must have a title with at most 30 characters                         |
|| 2. Task must have a brief description with at most 300 characters|
|| 3. Task must have an initial status "requested"|
| Notes     |                          |
------
| UC 01.01.02       | RequestorUsernameLimit           |
| -------------     |:---------------------------------|
| Related User Story        | US: 01.01.02                    |
| Participating Actors          | A task Requester                          |
| Goal     | Task requester cannot create a task with title more than 30 characters                          |
| Trigger     | tesk requester click create task button   |
| PreConditions     | 1. the task requester create a task with title more than 30 characters|
| PostConditions     | 1. Task is unable to created and task requester notice that                          |
| Basic Flow     | 1. the task requester click the create button with task with title more than 30 characters                          |
|| 2. task is unable to created|
|| 3. a message showed on the screen to notify the requester that the task title is more than 30 characters|
| Constraints     | |
| Notes     |                          |
------
| UC 01.01.02       | RequestorDescriptionLimit           |
| -------------     |:---------------------------------|
| Related User Story        | US: 01.01.03                    |
| Participating Actors          | A task Requester                          |
| Goal     | task requester cannot create a task with description more than 300 characters                          |
| Trigger     | task requester click create task button   |
| PreConditions     | 1. the task requester create a task with description more than 300 characters|
| PostConditions     | 1. Task is unable to created and task requester notice that                          |
| Basic Flow     | 1. the task requester click the create button with task with description more than 300 characters                          |
|| 2. task is unable to created|
|| 3. a message showed on the screen to notify the requester that the task description is more than 300 characters|
| Constraints     | |
| Notes     |                          |
------
| UC 01.02.01       | RequesterTaskView                |
| -------------     |:---------------------------------|
| Related User Story        | US: 01.02.01                    |
| Participating Actors          | The task requester                          |
| Goal     | Enables the task requester view a list of tasks with titles and status                          |
| Trigger     | The task requester click myTasks   |
| PreConditions     | 1. The task requester added task before|
| PostConditions     | 1. The task requester see the titles and status of a list of his/her tasks                           |
| Basic Flow     | 1. The system displays titles and status of each task of user in a listView form|
| Constraints     | |
| Notes     |                          |
------
| UC 01.03.01       | RequesterDetailModify            |
| -------------     |:---------------------------------|
| Related User Story        | US: 01.02.01,  01.03.01                    |
| Participating Actors          | The task requester                          |
| Goal     | Enables user to make change to an existing task                          |
| Trigger     | The task requester click a task in list where titles and status<br> of a list of tasks are displayed   |
| PreConditions     | 1. The task requester is shown a list of all tasks he created before |
|                   | 2. The task requester knows which task he want to modify|
|                   | 3. The task is at 'requested' status|
| PostConditions     | 1. Task information is successfully changed and stored|
|| 2. A success message displayed|
| Basic Flow     | 1. The system shows a list of tasks                          |
|| 2. The task requester choose a task|
|| 3. The system provides user with blanks and hints of description, title, and photograph|
|| 4. The task requester click the corresponding update button|
|| 4. The task requester updates corresponding task information|
|| 5. The system display a success message telling user<br> task is successfully generated|
|| 6. The task requestor is forced to go back to main page|
| Constraints     | 1. Task must have a title less than 30 characters                          |
|| 2. Task must have a brief description with less than 300 characters|
|| 3. Task must have an initial status|
| Notes     | 1. If user doesn't want to make change to an information<br> he/she can simply leave it alone                          |
------
| UC 01.04.01       | RequesterDetailDeleteTask        |
| -------------     |:---------------------------------|
| Related User Story        | US: 01.03.01
|| US: 01.04.01                    |
| Participating Actors          | The task requestor                          |
| Goal     | Enables user to delete a specific task                          |
| Trigger     | The task requester click delete button   |
| PreConditions     | 1. The task requester knows which task he/she wants to delete|
|                   | 2. The task requester knows how to modify a task's information|
| | 3. the task requester is current in the detail task activity and enter from requester my task|
| PostConditions     | 1. Task is deleted and removed                          |
|| 2. A success message displayed|
| Basic Flow     | 1. The system prompts user to delete current task                          |
|| 2. The task requester click the delete task button|
|| 3. The system delete the task|
|| 4. The system display a success message telling user<br> task is successfully deleted|
|| 5. The task requestor is forced to go back to main activity|
| Constraints     | 1. To delete task user must inside an interface where<br> he/she can modify task information                          |
| Notes     |                          |
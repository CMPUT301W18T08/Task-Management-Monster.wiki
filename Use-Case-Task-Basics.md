Need to specified the role of user : provider and requestor!
======

| Use Case 1        | AddNewTask                               |
| -------------     |:---------------------------------|
| Related User Story        | US: 01.01.01                    |
| Participating Actors          | User                          |
| Goal     | Enables user to create a new task                          |
| Trigger     | User click add task button   |
| PreConditions     | 1. User is able to provide a title, a brief<br> description and an initial status for the task|
|                   | 2. User is online
| PostConditions     | 1. New task is created and information is stored                          |
|| 2. A success message displayed|
| Basic Flow     | 1. The system provides blanks for user to fill information                          |
|| 2. User fill all blanks with corresponding information|
|| 3. The system prompts user to save change|
|| 4. User choose to save change|
|| 5. The system display a success message telling user<br> task is successfully generated|
|| 6. User is forced to go back to main page|
| Constraints     | 1. Task must have a title                          |
|| 2. Task must have a brief description|
|| 3. Task must have an initial status|
| Notes     |                          |
------
| Use Case 2        | ViewTask                               |
| -------------     |:---------------------------------|
| Related User Story        | US: 01.02.01                    |
| Participating Actors          | User                          |
| Goal     | Enables user view a list of tasks with titles and status                          |
| Trigger     | User click myTasks   |
| PreConditions     | 1. User added task before|
| PostConditions     | 1. User see the titles and status of a list of his/her tasks                           |
| Basic Flow     | 1. The system displays titles and status of each task<br> of user in a list form|
| Constraints     | |
| Notes     |                          |
------
| Use Case 3        | ModifyTask                               |
| -------------     |:---------------------------------|
| Related User Story        | US: 01.02.01,  01.03.01                    |
| Participating Actors          | User                          |
| Goal     | Enables user to make change to an existing task                          |
| Trigger     | User click a task in list where titles and status<br> of a list of tasks are displayed   |
| PreConditions     | 1. User is shown a list of all tasks he created before |
|                   | 2. User knows which task he want to modify|
| PostConditions     | 1. Task information is successfully changed and stored|
|| 2. A success message displayed|
| Basic Flow     | 1. The system shows a list of tasks                          |
|| 2. User choose a task|
|| 3. The system provides user with blanks and hints|
|| 4. User updates corresponding task information|
|| 5. The system display a success message telling user<br> task is successfully generated|
|| 6. User is forced to go back to previous page|
| Constraints     | 1. Task must have a title                          |
|| 2. Task must have a brief description|
|| 3. Task must have an initial status|
| Notes     | 1. If user doesn't want to make change to an information<br> he/she can simply leave it alone                          |
------
| Use Case 4        | DeleteTask                               |
| -------------     |:---------------------------------|
| Related User Story        | US: 01.03.01,  01.04.01                    |
| Participating Actors          | User                          |
| Goal     | Enables user to delete a specific task                          |
| Trigger     | User click delete button   |
| PreConditions     | 1. User knows which task he/she wants to delete|
|                   | 2. User knows how to modify a task's information
| PostConditions     | 1. Task is deleted and removed                          |
|| 2. A success message displayed|
| Basic Flow     | 1. The system prompts user to delete current task                          |
|| 2. User choose to delete task|
|| 5. The system display a success message telling user<br> task is successfully deleted|
|| 6. User is forced to go back to previous page|
| Constraints     | 1. To delete task user must inside an interface where<br> he/she can modify task information                          |
| Notes     |                          |
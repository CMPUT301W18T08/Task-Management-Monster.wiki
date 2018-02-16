Task Done

US 07.01.01
As a task requester, I want to set a task with status: assigned to have status: done, when it is completed.

US 07.02.01
As a task requester, I want to set a task with status: assigned to have status: requested, when it is not completed.

Offline behavior

US 08.01.01
As a task requester, I want to add or edit tasks while off the network, and have these changes synchronized once I regain connectivity.



| UC 07.01.01       | UserSetTaskStatus                   |
| -------------     |:---------------------------------|
| Related User Story        | US: 07.02.01                   |
| Participating Actors          | User                          |
| Goal     | Enables user to set task status to done                         |
| Trigger     | The task is done by provider |
| PreConditions    | User knows which task is done 
| PostConditions     | The task user chooses to set has the status done.                            |
| Basic Flow     | 1. User                            |
|| 2. User mark a task|
|| 3. The system prompts user to choose among modify, viewDetail or delete|
|| 4. User choose viewDetail|
|| 5. The system display title, description, status, and lowest bid so far of task |
| Constraints     | 1. User must in myTasks interface                          |
| Notes     |                          |
------

| UC 02.02.01       | (This task case will need to be changed due to serious problem)                               |
| -------------     |:---------------------------------|
| Related User Story        | US: 01.02.01, 02.02.01                   |
| Participating Actors          | User                          |
| Goal     | Enables user to modify task's status                          |
| Trigger     | User mark a task in myTasks and choose modify   |
| PreConditions     | 1. User knows what status should the task be in|
| PostConditions     | User successfully modified task status                           |
| Basic Flow     | 1. The system prompts user to select a task in the list                          |
|| 2. User mark a task|
|| 3. The system prompts user to choose among modify, viewDetail or delete|
|| 4. User choose modify|
|| 5. The system choose task status from requested, bidded, assigned, or done|
|| 6. User confirm change|
|| 7. The system display success message and quit|
| Constraints     | 1. User must in myTasks interface                          |
| Notes     |                          |
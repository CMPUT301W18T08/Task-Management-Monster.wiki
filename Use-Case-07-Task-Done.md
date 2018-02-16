| UC 07.01.01       | SetTaskStatusDone                  |
| -------------     |:---------------------------------|
| Related User Story        | US: 07.02.01                   |
| Participating Actors          | Requester                          |
| Goal     | Enables user to set task status to "done"                         |
| Trigger     | The task is done by provider |
| PreConditions    | User knows which task is done 
| PostConditions     | The task user chooses to set has the status done.                            |
| Basic Flow     | 1. System shows the task list to user on main page.                            |
|| 2. User clicks the task in the list he wants to modify status.
|| 3. The system prompts user to choose among modify, viewDetail or delete
|| 4. User choose modify
|| 5. The system display title, description, status, and lowest bid so far of task
|| 6. User choose the status and change the status to "done".   |
| Constraints     | User must in main activity interface                          |

------
| UC 07.02.01       | SetTaskStatusRequested                              |
| -------------     |:---------------------------------|
| Related User Story        | US: 07.01.01                    |
| Participating Actors          | Requester                          |
| Goal     | Enables user to set task status to "requested"                          |
| Trigger     | The task is not done by provider |
| PreConditions    | User knows which task is not done 
| PostConditions     | The task user chooses to set has the status requested.                            |
| Basic Flow     | 1. System shows the task list to user on main page.                            |
|| 2. User clicks the task in the list he wants to modify status.
|| 3. The system prompts user to choose among modify, viewDetail or delete
|| 4. User choose modify
|| 5. The system display title, description, status, and lowest bid so far of task
|| 6. User choose the status and change the status to "requested".   |
| Constraints     | User must in main activity interface                          |
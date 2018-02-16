
Offline behavior

US 08.01.01
As a task requester, I want to add or edit tasks while off the network, and have these changes synchronized once I regain connectivity.



| UC 08.01.01       | HandleTaskOffline                  |
| -------------     |:---------------------------------|
| Related User Story        | US: Unknown for now                   |
| Participating Actors          | Requester                          |
| Goal     | Enables user to add or edit tasks while off the network, and have these changes synchronized once I regain connectivity.                        |
| Trigger     | Users needs to add or edit tasks while off the network but off the network |
| PreConditions    | User in the main page  
| PostConditions     | Tasks are added or edited while off the network and these changes synchronized when the regain connectivity .                            |
| Basic Flow     | 1. User is on the main page press the add button/click the task in the task list.                            |
|| 2. User enters the task information and clicks finish./User edits the task detail information in the existing task and clicks finish.
|| 3. The system prompts the information that "You are in offline mode now, these new changes will be synchronized once you reconnect to the network."
|| 4. User reconnects the network.
|| 5. The changes made by user been saved to the cloud.   |
| Constraints     | User is offline and on the main activity.                          |

------
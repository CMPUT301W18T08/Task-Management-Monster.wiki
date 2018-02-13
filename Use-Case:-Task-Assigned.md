(will use table later)
----------

| UC 05.06.01       | RequesterAcceptBid               |
| -------------     |:---------------------------------|
| Related User Story        | US: 05.06.01                    |
| Participating Actors          | A task requester  (primary)                          |
| Goal     | The task requester accept a bid on one of his request task                          |
| Trigger     | The task requester click a bid in the list in detail information of his task   |
| PreConditions     | The task has at least one bid and the task requester know which bid he what to accept      |
| PostConditions     | On success, the system set the task’s status to assigned, assign this task to the provider of this bid. All other bid for this task is deleted.|
| Basic Flow     | 1. The task requester click a bid in the list of bid of one of his request.                          |
|| 2. The system prompts the option of operation on this bid.|
|| 3. The task requester choose the accept button.|
|| 4. The system set the task’s status to assigned.|
|| 5. The system assign the task to the task provider offer the bid.|
|| 6. The system delete all other bid on this task.|

----------

| UC 05.07.01       | RequesterDeclineBid              |
| -------------     |:---------------------------------|
| Related User Story        | US: 05.07.01                    |
| Participating Actors          | The task requester  (primary)                          |
| Goal     | The task requester decline a bid on one of his request task                          |
| Trigger     | The task requester click a bid in the list in detail information of his task.   |
| PreConditions     | The task has at least one bid and the task requester know which bid he what to decline.      |
| PostConditions     | On success, the system delete the bid on this task|
| Basic Flow     | 1. The task requester click a bid in the list of bid of one of his request.                          |
|| 2. The system prompts the option of operation on this bid.|
|| 3. The task requester choose the decline button.|
|| 4. The system delete the bid.|
----------

| UC 06.02.01       | RequesterViewAssignTask          |
| -------------     |:---------------------------------|
| Related User Story        | US: 06.02.01                    |
| Participating Actors          | The task requester (primary)                          |
| Goal     | The task requester views the detail information of one of his requested that in assigned status.                          |
| Trigger     | The task requester click one of his task in the list of task requested by him in assigned status.   |
| PreConditions     | The task requester is currently in the ‘my task’ activity.      |
| PostConditions     | On success, the list of task requester’s task that in assigned status along the information is displayed.|
| Basic Flow     | 1. The task requester click the view requester assigned task button (currently named)                          |
|| 2. The system lists all task requester’s task in assigned status with information in a list, include 
ask provider username, title, status, and accepted bid|
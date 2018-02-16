

| UC 06.01.01       | ProviderTaskAssignTask           |
| -------------     |:---------------------------------|
| Related User Story        | US: 06.01.01                    |
| Participating Actors          | The task provider (primary)                          |
| Goal     | The task provider view a list of task assigned to him with detail information listed for each task.                          |
| Trigger     | The task provider click the button (not yet decided the name) for view his requested task.   |
| PreConditions     | The task provider is currently in the ‘my task’ activity.      |
| PostConditions     | On success, the list of task assigned to task provider along the information is displayed.|
| Basic Flow     | 1. The task provider click the view provider assigned task button (currently named)                          |
|| 2. The system lists all tasked assigned to the task provider, include task requester username, title, status, and task provider’s accepted bid|

----------

| UC 06.02.01       | RequesterTaskAssignTask          |
| -------------     |:---------------------------------|
| Related User Story        | US: 06.02.01                    |
| Participating Actors          | The task requester (primary)                          |
| Goal     | The task requester views the detail information of one of his requested that in assigned status.                          |
| Trigger     | The task provider click the button (not yet decided the name) for view his requested task.   |
| PreConditions     | The task requester is currently in the ‘my task’ activity.      |
| PostConditions     | On success, the list of task requester’s task that in assigned status along the information is displayed.|
| Basic Flow     | 1. The task requester click the view requester assigned task button (currently named)                          |
|| 2. The system lists all task requester’s task in assigned status with information in a list, include provider username, title, status, and accepted bid|
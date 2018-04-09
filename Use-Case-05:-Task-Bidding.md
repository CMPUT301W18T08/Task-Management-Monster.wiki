(will use table later)

-------------------

| UC 05.01.01       | ProviderSearchBidForTask                 |
| -------------     |:---------------------------------|
| Related User Story        | US: 05.01.01                    |
| Participating Actors          | A task provider (primary)                          |
| Goal     | The task provider bid on a chosen task                          |
| Trigger     | The task provider click a task in the list of search result of task   |
| PreConditions     | The task provider know which task he wants to bid and the monetary amount.       |
| PostConditions     | On success, the task provider add a new bid on the chosen task with specific amount, and add it to his task list. |
| Basic Flow     | 1. The system prompts tasks in the search result in the task list.                          |
|| 2. The task provider chose the task in the search list.|
|| 3. System prompts the detail information of the chosen task, and provide option for bids and amount the task provider want to bids.|
|| 4. The task provider enter the amount he wants to bid for this task and chooses bid button.|
|| 5. System record the new bid and add it into the task provider’s my bid list.|
|| 6. System set the task into bided status if not already in this status.|

-------------------

| UC 05.02.01       | ProviderDetailBidTask              |
| -------------     |:---------------------------------|
| Related User Story        | US: 05.02.01                    |
| Participating Actors          | The task provider (primary)                          |
| Goal     | The task provider view a list of task he bid on with summary information listed for each task.                          |
| Trigger     | The task provider click the button (not yet decided the name) for view his bided task.   |
| PreConditions     | The task provider is currently in the ‘my task’ activity.       |
| PostConditions     | On success, the list of task bided by the task provider along the information is displayed. |
| Basic Flow     | 1. The task provider click the view my bided task button (currently named ‘my provide task’).                          |
|| 2. The System lists all tasked bided by the task provider, with each task’s username, title, status, lowest bid and the task provider’s bid.|

-------------------

| UC 05.03.01       | UserMainNotifiedNewBid               |
| -------------     |:---------------------------------|
| Related User Story        | US: 05.03.01                    |
| Participating Actors          | A task requester (primary)                          |
| Goal     | Notified a new bid on my tasks                          |
| Trigger     | One of the task requester’s task receive a new bid   |
| PreConditions     | The user on the main hub (current name: initial working page)       |
| PostConditions     | On success, the task requester can click the message in the message list and enter the corresponding task that has a new bid on it|
| Basic Flow     | 1. The task requester are in the main hub.                          |
|| 2. The system noticed a new bid on one of the task requester|
|| 3. The system generate a new message from the information about the task and bid|
|| 4. The system primped  the message on the user’s message list in the main hub|
|| 5. The task requester notice the new message|

------

| UC 05.04.01       | RequesterDetailBidTask             |
| -------------     |:---------------------------------|
| Related User Story        | US: 05.04.01                    |
| Participating Actors          | A task requester (primary)                          |
| Goal     | The task requester view a list of task he post that currently in the status bided.                          |
| Trigger     | The task requester click the button (not yet decided the name) for view his task that has at least one bid.   |
| PreConditions     | The task requester is currently in the ‘my task’ activity.       |
| PostConditions     | On success, the task requester view a list of tasks that he requested and already in the bided status. |
| Basic Flow     | 1. Task requesters choose the button to view the tasks he requested and currently has one or more bid (name not yet decided).                          |
|| 2. The System list all the task requester’s tasks that has one or more bid on it.|

-------------------

| UC 05.05.01       | RequesterDetailBidDetail           |
| -------------     |:---------------------------------|
| Related User Story        | US: 05.05.01                    |
| Participating Actors          | A task requester (primary)                          |
| Goal     | The task requester views the detail information of one of his requested that has at least one bid.                          |
| Trigger     | The task requester click one of his task in the list of task requested by him in bided status.   |
| PreConditions     | The task requester know which task he wants to view.       |
| PostConditions     | On success, the task requester see the every detail information of tasked he requested in bided status, including a list of every bid for this task. |
| Basic Flow     | 1. The system list all of the task requester’s task in bided status.                          |
|| 2. The task requester click the task he wants to view.|
|| 3. The system print the information, including list of bid for this task.|

-------

| UC 05.06.01       | RequesterDetailAcceptBid               |
| -------------     |:---------------------------------|
| Related User Story        | US: 05.06.01                    |
| Participating Actors          | A task requester  (primary)                          |
| Goal     | The task requester accept a bid on one of his request task                          |
| Trigger     | The task requester click a bid in the list in detail information of his task   |
| PreConditions     | The task has at least one bid and the task requester know which bid he what to accept      |
| PostConditions     | 1. On success, the system set the task’s status to assigned, assign this task to the provider of this bid. |
|      | 2. All other bid have been declined|
| Basic Flow     | 1. The task requester click a bid in the list of bid of one of his request.                          |
|| 2. The system prompts the option of operation on this bid.|
|| 3. The task requester choose the accept button.|
|| 4. The system set the task’s status to assigned.|
|| 5. The system assign the task to the task provider offer the bid.|
|| 6. The system delete all other bid on this task.|

-------

| UC 05.07.01       | RequesterDetailDeclineBid              |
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
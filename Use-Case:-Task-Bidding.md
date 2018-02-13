Use Case Number|UC 05.01.01
------------ | -------------
Use Case Name| SearchBidForTask
Participating Actors| A task provider (primary)
Goal| The task provider bid on a chosen task
Trigger| The task provider click a task in the list of search result of task
Precondition| The task provider know which task he wants to bid and the monetary amount
Postcondition| On success, the task provider add a new bid on the chosen task with specific amount, and add it to his task list. 
Basic Flow| 1. The system prompts tasks in the search result in the task list. 
 |2. The task provider chose the task in the search list.
 |3. System prompts the detail information of the chosen task, and provide option for bids and amount the task provider want to bids.
|4. The task provider enter the amount he wants to bid for this task and chooses bid button.
|5. System record the new bid and add it into the task provider’s my bid list.
|6. System set the task into bided status if not already in this status.

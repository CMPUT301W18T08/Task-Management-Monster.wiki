(will use table later)
----------
UC 05.03.01
-
User Case Name:
MainNotifiedNewBid

Participating Actors:
A task requester (primary)

Goal:
Notified a new bid on my tasks

Trigger:
One of the task requester’s task receive a new bid.

Precondition:
The user on the main hub (current name: initial working page).

Postcondition:
On success, the task requester can click the message in the message list and enter the corresponding task that has a new bid on it.

Basic Flow:
1. The task requester are in the main hub.
2. The system noticed a new bid on one of the task requester
3. The system generate a new message from the information about the task and bid
4. The system primped  the message on the user’s message list in the main hub.
5. The task requester notice the new message.

| UC 05.03.01       | MainNotifiedNewBid               |
| -------------     |:---------------------------------|
| Related User Story        | US: 05.03.01                    |
| Participating Actors          | A task requester (primary)                          |
| Goal     | Notified a new bid on my tasks                          |
| Trigger     | One of the task requester’s task receive a new bid   |
| PreConditions     | The user on the main hub (current name: initial working page)       |
| PostConditions     | On success, the task requester can click the message in the message list and enter the corresponding task that has a new bid on it.|
| Basic Flow     | 1. The task requester are in the main hub.                          |
|| 2. The system noticed a new bid on one of the task requester|
|| 3. The system generate a new message from the information about the task and bid|
|| 4. The system primped  the message on the user’s message list in the main hub|
|| 5. The task requester notice the new message.|

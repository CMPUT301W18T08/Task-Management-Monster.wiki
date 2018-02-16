| UC 10.01.01       | CreateGeo        |
| -------------     |:---------------------------------|
| Related User Story        | US: 10.01.01                    |
| Participating Actors          | A task requester (primary)                          |
| Goal     | The task requestor is able to set a geo location on a map when he create task|
| Trigger     | The task requestor click the “Add geo location” button   |
| PreConditions     | The task requestor enter the information of task in create task page      |
| PostConditions     | On success, a geo location is created on the map |
| Basic Flow     | 1. The task requester finished created new task step|
|| 2.The system prompts user to create a geo location on map|
|| 3.The task requester chooses a location to create geo location|
---------------
| UC 10.02.01       | ViewGeo            |
| -------------     |:---------------------------------|
| Related User Story        | US: 10.02.01              |
|| US: 10.03.01                    |
| Participating Actors          | user                        |
| Goal     | User is able to see a map of all tasks with status that are within 5 km of my current location |
| Trigger     | User clicks map button in main page |
| PreConditions    | User in the map page  
| PostConditions     | On success, user is able to view and access detail of clicked task and map will show all tasks with status that are within 5 km of user current location                      |
| Basic Flow| 1. System shows show all tasks with status that are within 5 km of user current location |
|| 2. User clicks one of geo location
|| 3. System shows detail of clicked geo location

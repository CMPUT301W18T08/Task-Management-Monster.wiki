| UC 09.01.01       | RequesterNewTaskAddPhoto         |
| -------------     |:---------------------------------|
| Related User Story        | US: 09.01.01                    |
|| US: 09.03.01|
| Participating Actors          | A task requestor (primary)                          |
| Goal     | The task requestor attach one or more viewable photographs when creating new task                          |
| Trigger     | The task requester click the “Add Photograph” button   |
| PreConditions     | 1. The task requestor has photograph and know which one he wants to add       |
|| 2. The task requestor’s photograph size is within the size constrain |
| PostConditions     | On success, the photographs is stored and able to be view along with the detail information of the task. |
| Basic Flow     | 1.The system ask the task requester provide necessary information to create a new task.|
|| 2.The task requester click the “Add Photograph” button.|
|| 3.The system ask the source of the photographs|
|| 4.The task requester provide the photographs.|
|| 5.The system store the photograph. |
|| 6.The task requestor click the finish button.|
|| 7.The system store all photograph in the database.|
|| 8.The task requester already finish all the necessary part to create a new task|
| Exception     | 5.1 if photograph is not within size constrain (65535 byte), the system will not store the photograph and send a error message to the task requester.|

| UC 09.01.02       | RequesterPhotoLimit         |
| -------------     |:---------------------------------|
| Related User Story        | US: 09.01.02                    |
| Participating Actors          | A task requester (primary)                          |
| Goal     | Task requester cannot attach more than 10 photograph on a task                         |
| Trigger     | The task requester click the “Add Photograph” button   |
| PreConditions     | 1. The task requester has photograph and know which one he wants to add       |
|| 2. The task requester has attach 10 photographs |
| PostConditions     | 1. The system do not add the additional photograph |
| | 2. Task requester notice he has more than 10 photograph|
| Basic Flow     | 1.The system ask the task requester provide necessary information to create a new task.|
|| 2.The task requester click the “Add Photograph” button.|
|| 3.The system ask the source of the photographs|
|| 4.The task requester provide the photographs.|
|| 5.The task requester save the photographs.|
|| 6.The system notice the task requester has attached more than 10 photographs|
|| 7.The system not store the additional photograph in the task|
|| 8.The system print message to notify the task requester that he has more than 10 photographs|
| Exception     | 5.1 if photograph is not within constrain, the system will not store the photograph and send a error message to the task requestor.|


| UC 09.02.01       | UserDetailViewPhoto          |
| -------------     |:---------------------------------|
| Related User Story        | US: 09.02.01                    |
| Participating Actors          | A user (primary)                          |
| Goal     | The user view the photograph attached to a task                          |
| Trigger     | The user enter the detail information page of a task   |
| PreConditions     | The task has one or more photograph attached with it       |
| PostConditions     | On success, the user is able to see the detail information page of the task |
| Basic Flow     | 1. The user enter the detail information page of a task |
|| 2. The user click the image button to enter the photo listView page |
|| 3. The system show the attached photograph on the page |
|| 4. The user view a listview photographs attach to a task |
|| 5. The user click one of the image in the listView|
|| 6. The system open the detail image view|
|| 7. The user see the clicked image|

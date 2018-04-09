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
| Exception     | 5.1 if photograph is not within constrain, the system will not store the photograph and send a error message to the task requester.|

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
|| 2. The system show the attached photograph on the page |
|| 3. The user view the photographs attach to a task |


| UC 09.03.01       | AdminSettingChangePhotoSize      |
| -------------     |:---------------------------------|
| Related User Story        | US: 09.03.01                    |
| Participating Actors          | A sys admin(primary)                          |
| Goal     | The sys admin set the size upper limit of size of photographs that all task requestor can attached.                          |
| Trigger     | The sys admin click the “change setting” button   |
| PreConditions     | The sys admin know the size of the upper limit of size of photographs he want to set.       |
| PostConditions     | On success, the system store the new upper limit size of the photograph that a task can attached and enforced on new task created after the new size constrain are set. |
| Basic Flow     | 1. The sys admin in his main page |
|| 2. The system prompt the current setting of all statistic |
|| 3. The sys admin click the “change size” button |
|| 4. The system prompt the sys admin enter the new upper limit size of photograph |
|| 5. The sys admin enter the new amount and click “save” button |
|| 6. The system save new value and return to the original page. |
|| 7. The sys admin can view the new value on the setting page. |

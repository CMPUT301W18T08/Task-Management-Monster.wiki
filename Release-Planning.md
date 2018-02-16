// will be rewritten tonight. see you Friday.

# Project part 2 planning


Project part 3 planning
------
(will be discussed at Friday)


Project part 4 planning
------
For project part 4, our goal is to implement the basic application for the task requestor and task provider. The prototype should be a functional simple version of the desired end product of the project but can achieve all the necessary task the product need to preform. 

The prototype should like:
A user of the app could be both a task requester and a task provider. A task provider can offer their service by making a monetary bid on a task. The task requester can accept a bid, so the task is assigned to the winning task provider. The task requester can denote when the task is done.

In detail, the prototype should be a basic working android application that satisfied the user's basic need of signup and login, creating/ searching and biding a task, accepting a bid for task, view the current task in either role of requestor or provider, and done a task, view detail of each task and do the corresponding action. 

The more risky and potential very time costing task that will be move to part 5 include:
- keyword searching (involve database application and optimization if data too large, required more time)
- Geolocation and Maps (necessary technology required further study)
- Photographs (necessary technology required further study)
- Offline behaviour (necessary technology required further study and testing)
- Message notified to user (time costing task for managing message from different source)
- Any potential complexed Interactive interface.
- Changing the base setting of the application from sys Admin account.
- Complexed graph and art feature.
- Most of the exception and rare situation.

The project part 4 will only focus on the basic function of the project and aim to deliver a working and reliable prototype that meet the basic functional need of the customer.

(The above information may change during the meeting between the goups)

Detail component of project 4:
-------
**[Login the app]**
1. create new account
     - UC 03.01.01
2. login with existing account 
     - (required new use case)

**[Modify profile]**
1. View one's own user information. 
     - (may required new use case)
2. Modify some information about profile 
     - UC 03.02.01
3. view a page of a user's contact and other information after click his username
     - UC 03.03.01

**[Requestor: create new task]**
1. Create new task 
     - US 01.01.01

(note: for provider and requestor, each should has independent use case for view 'mytask' list (currently named) as they are in separate activity for easier management of user's independent role as task requestor and task provider )

**[Provider: view and bid on task]**
1. View a list of task
     - UC 04.01.01 (currently not required keyword search, just view list. may required new use case)
2. View detail information of each task 
     - UC 05.02.01
3. Bid on a chosen task 
     - UC 05.01.01

**[Requestor: Mytask]**
1. View a list of task of the requestor
     - UC 01.02.01

2. required discussion: View a list of task of requestor that are in status bided (will discuss)
     - UC 05.04.01
3. required discussion: View a list of task of requestor that are in status accepted (will discuss)
     - UC 06.02.01

**[Requestor: Mytask view detail]**
1. View detail information of the requestor
     - UC 02.01.01
     - UC 02.02.01
2. Modify the information of an requestor's task
     - UC 01.03.01
3. Delete an requestor's task
     - UC 01.04.01
4. View a list of bid for a bided status task
     - UC 05.04.01
5. Set the status of a assigned task to done or requested (requestor change status)
     - UC 07.01.01
     - UC 07.02.01

below three required further discussion for a extra bid detail information page

6. View a list of bid of a requestor's requestor (will discuss)
     - UC 05.05.01
7.  Decline a bid from a list of bid in detail information page of this bid (will discuss)
     - UC 05.07.01
8. accept a bid in the detail information page of a bid (will discuss)
     - UC 05.06.01

**[Provider: Mytask]**
1. View a list of task that provider bided / being assigned.
 
2. required discussion: View a list of task that provider has bided (will discuss)
     - UC 05.02.01
3. required discussion: View a list of task that privider has assigned (will discuss)
     - UC 06.01.01

**[Provider: Mytask view detail]**
1. View detail information of the provider
     - UC 02.01.01
     - UC 02.02.01

**The below application category will not be included in the part 4:**
     **- offline behaviour**
     **- Photographs**
     **- Geolocation and Maps**

------
Some thought about rule for naming the task case:

who (user / requestor / provider)
+
Activity
+
Description of the action

Activity include:
Detail: view detail of a task
Main: main page
(will added after discusstion)
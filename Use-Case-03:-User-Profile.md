-------------------

| UC 03.01.01       | UserloginSignUp                 |
| -------------     |:---------------------------------|
| Related User Story        | US: 03.01.01|
|| US: 03.01.03                    |
| Participating Actors          | User                         |
| Goal     | User is able to sign up with a unique username and user's contact information                 |
| Trigger     | User clicks the sign up button   |
| PreConditions     | User has valid contact information      |
| PostConditions     | On success, user's profile with a unique username is created |
| Basic Flow     | 1. The system prompts user to choose between sign in and sign up                         |
|| 2. User chooses sign up
|| 3. The system prompts user to enter an user name and user's email and user's phone number|
|| 4. User enters username and contact information of email and phone number|
|| 5. System checks the entered username is unique or not|
|| 6. If user name is not unique, system prompts user to enter another username. Otherwise, sign up successfully|
|Constraint| The user name but be unique and not exist yet|

-------------------
-------------------

| UC 03.01.02       | UserNameMinimum                 |
| -------------     |:---------------------------------|
| Related User Story        | US: 03.01.02                    |
| Participating Actors          | User                         |
| Goal     | User cannot create a user name less than 8 characters                 |
| Trigger     | User clicks the create new user button |
| PreConditions     | 1. User is in register activity page      |
|      | 2. new user's username is less than 8 characters       |
| PostConditions     | 1. The task is not able to be creates |
|      | 2. The user notify that the username is less than 8 characters |
| Basic Flow     | 1. The user click the create new user button                        |
|| 2. The system notice the username is less than 8 characters|
|| 3. new user cannot be created|
|| 4. The system prompts the message the user that username is less than 8 characters|

-------------------
-------------------

| UC 03.02.01       | UserSetEditProfile              |
| -------------     |:---------------------------------|
| Related User Story        | US: 03.02.01                    |
| Participating Actors          | User                         |
| Goal     | User is able to edit contact information of user's profile                 |
| Trigger     | User clicks the edit button in profile page  |
| PreConditions     | User enter the profile page    |
| PostConditions     | On success, contact information in user's profile changed |
| Basic Flow     | 1. The system prompts user to enter new contact information                         |
|| 2. User enters his new contact information
|| 3. User clicks save button|
|| 4. System accepts new contact information and make change in database|
|| 5. System print the change in contact information|

-------------------
-------------------

| UC 03.03.01       | UserLoginRtrieveName                 |
| -------------     |:---------------------------------|
| Related User Story        | US: 03.03.01                    |
| Participating Actors          | User                         |
| Goal     | User is able to retrieve username and see its contact information by clicking that username        |
| Trigger     | User clicks shown username   |
| PreConditions      | user's contact information not already showed on the activity  |
| PostConditions     | On success, User is able to see corresponding contact information of clicked username |
| Basic Flow     | 2. User clicks username|
|| 3. The system shows the user's contact information|
-------------------

### System Tests Documentation

#### User Story 1: User Registration
- **Test Scenario**: Register with valid credentials
  - **Preconditions**: User is on the Register page.
  - **Steps**: 
    1. Enter a valid username.
    2. Enter a valid email address.
    3. Enter a password and confirm the password.
    4. Click on the "Register" button.
  - **Expected Result**: User is registered and redirected to the login page.
  - **Actual Result**: [User is registered and redirected to login page]

- **Test Scenario**: Register with existing credentials
  - **Preconditions**: User is on the Register page.
  - **Steps**: 
    1. Enter an existing username.
    2. Enter an existing email address.
    3. Enter a password and confirm the password.
    4. Click on the "Register" button.
  - **Expected Result**: User receives an error message indicating the username or email already exists.
  - **Actual Result**: [User receives an error message indicating the username or email already exists.]

#### User Story 2: User Login
- **Test Scenario**: Login with correct credentials
  - **Preconditions**: User has a registered account and is on the Home page.
  - **Steps**: 
    1. Enter a valid username.
    2. Enter the correct password.
    3. Click on the "Login" button.
  - **Expected Result**: User is logged in and remains on the Home page with user-specific information displayed.
  - **Actual Result**: [User is logged in and remains on the Home page with user-specific information displayed.]

- **Test Scenario**: Login with incorrect password
  - **Preconditions**: User has a registered account and is on the Home page.
  - **Steps**: 
    1. Enter a valid username.
    2. Enter an incorrect password.
    3. Click on the "Login" button.
  - **Expected Result**: User receives an error message indicating the password is incorrect.
  - **Actual Result**: [User receives an error message indicating the password is incorrect.]

#### User Story 3: Starting an Activity
- **Test Scenario**: Start a new activity
  - **Preconditions**: User is logged in and on the Activities page.
  - **Steps**: 
    1. Select an activity from the list.
    2. Click on the "Start activity" button.
  - **Expected Result**: The activity starts, and the timer begins to record the elapsed time.
  - **Actual Result**: [The activity starts, and the timer begins to record the elapsed time.]

- **Test Scenario**: Attempt to start multiple activities
  - **Preconditions**: User is logged in and has an ongoing activity.
  - **Steps**: 
    1. Navigate back to the Activities page.
    2. Select another activity and try to start it.
  - **Expected Result**: The user is either prevented from starting a new activity or the existing activity is paused/stopped.
  - **Actual Result**: [The user is either prevented from starting a new activity or the existing activity is paused/stopped.]

#### User Story 4: Viewing Activity Results
- **Test Scenario**: View results of an activity
  - **Preconditions**: User has completed an activity and is on the Activity results page.
  - **Steps**: 
    1. Review the displayed results of the activity.
  - **Expected Result**: The results accurately reflect the user's performance during the activity.
  - **Actual Result**: [The results accurately reflect the user's performance during the activity.]

- **Test Scenario**: Accessing the map
  - **Preconditions**: User is actively engaged in an activity and want to join other members.
  - **Steps**: 
    1. Click on the "Map" button or tab.
  - **Expected Result**: The map displays the possible events to join, and the user press join, and gets in the list of the members.
  - **Actual Result**: [The map displays the possible events to join, and the user press join, and gets in the list of the members.]

#### User Story 5: Interacting with the Chat Feature
- **Test Scenario**: Initiate a chat with a friend
  - **Preconditions**: User is logged in and on the Chat page.
  - **Steps**: 
    1. Click on a friend's name to start a chat.
    2. Type a message and send it.
  - **Expected Result**: The message is sent, and a chat history is visible.
  - **Actual Result**: [The message is sent, and a chat history is visible.]

- **Test Scenario**: Receive a chat message
  - **Preconditions**: User is logged in and has the chat page open.
  - **Steps**: 
    1. Wait for a friend to send a message.
  - **Expected Result**: A message appears, and the message is received in real-time.
  - **Actual Result**: [A message appears, and the message is received in real-time.]


# Documentation

## Components
### EditSet

#### Props
* `modalVisible` Determines whether or not the modal responsible for editing the reps and sets is visible
* `displayModal` A function that toggles the modal on and off

#### Methods
* `handleFormSubmit` Processes the data from the modal form once it has been submitted

### Set 
#### Props
* `setNumber` The set number of this set (1-n)
* `reps` The  number of reps to be doone during this set
* `weight` The weight that is going to be done for this set
* `editSet` A function that tells the component what to do when the user tries to edit the set


### WorkoutPanel
#### Props
* `exercise` - Defines which excercise this workout panel is for

#### State
* `modalVisible` -Determines whether the modal to edit workouts is visible

#### Methods
* `displayModal` - Code that toggles the modal view on and off


### CalendarPicker

#### State
* `users` - Contains objects representing periods of occupied time
* `date` - Represents the current date viewed
* `hour` - Represents the starting hour of new calendar event
* `minute` - Represents the starting minute of new calendar event
* `durationhour` - Determines how many hours the calendar event lasts
* `durationminute` - Determines how many additional minutes the calendar event lasts
* `text` - Determines the content of the calendar event
* `showSchedule` - Determines whether the schedule of the date is shown


#### Methods

```javascript
/**
* getScheduleObjects: (words in 'word' represent state) Adds objects to the 'users' array that represent periods of time from the local calendar.
*@param calendarday Object: Accept an array of calendar events from the local calendar
*/
```

```javascript
/**
* async addEvent: (words in 'word' represent state) Asks the user permission to access the local Calendar. Upon receiving an allow, inserts a calendar event on 'date' with the title of 'text' beginning at 'hour' hours and 'minute' minutes. The event lasts for 'durationhour' hours and 'durationminute' minutes.
*/
```

```javascript
/**
* async getEvent: (words in 'word' represent state) Asks the user permission to access the local Calendar. Upon receiving an allow, grants an array of calendar events from the local calendar and uses getScheduleObjects(Object[]) to receive array and insert new events into the 'users' array.
*/
```

```javascript
/**
*insertCalendarEvent(): return whether or not an event can be added based on if event occupies the time slot of another.
*@return pass Boolean: returns boolean
*/
```

```javascript
/**
* async changeCalendarState: Switches the showSchedule state from true to false and vice versa
*/
```

```javascript
/**
* secondstoheight: returns portion of seconds from total seconds of day and multiplied by the height of the view
*@param height Number: Height of the total view
*@param seconds Number: Number of seconds that the event lasts
*@return pass Number: returns Number
*/
```

### FormTrain
#### Props
* `type` Determines the array of types that the inputs will be
* `name` Determine the array of names that the inputs will be
#### State
* `statistic` Determines the value that will be pushed into the input array
* `counter` Determines which input will be in view
* `typeholder` Contains an array of the types of inputs
* `nameholder` Contains an array of the names of inputs
* `inputholder` Contains an array of the of inputs
* `offsetX` Determines the starting coordinate of the animated content
* `step` Determines which page is to be used

#### Methods
```javascript
/**
* finishOnboarding : Inserts an user object created by the namearray, typearray, and inputarray into a database
*@param namearray String[]: Accept an array of strings representing the name of inputs
*@param typearray String[]: Accept an array of strings representing the type of inputs
*@param inputarray String[]: Accept an array of strings representing the inputs
*/
```

```javascript
/**
* handleClick (event) : Changes the input screen to go to the next input. Upon finishing the final step, finishOnboarding accepts inputs and is triggered.
*/
```

```javascript
/**
* handleBackClick (event) : Changes the input screen to go to the input before.
*/
```

```javascript
/**
* handleSkipClick (event) : Skips the input sequence.
*/
```

### Login
#### Props
* `showRegistration()` A function that will navigate to registration
#### State
* `email` Determines the user's email
* `password` Determines the password for the account

#### Methods
```javascript
/**
* firebase.auth().onAuthStateChanged : If a user is received, sign the user in. Else, sign out.
*@param user Object: Accepts a user object.
*/
```

```javascript
/**
* loginUser : Login function for a user's email and password
*@param email String: Email of user
*@param password String: Password of user
*/
```

### Register
#### Props
* `startOnboardingFunction()` A function that will begin the On-boarding sequence
* `showLogin()` A function that will show login
#### State
* `email` Determines the user's email
* `password` Determines the password for the account
* `passwordtwo` Determines the password to compare and match
#### Methods

```javascript
/**
* signupUser : Creates new user depending on parameters
*@param email String: The email of the new user
*@param password String: The password of the new user
*@param passwordtwo String: The confirmation password of new user
*/
```

### DrawerNav
The main hub component of the application. Dispalys to TabNav.js (default) and Settings.js
No paramaters or methods.

### SideBar
The presentational component of DrawerNav. A side bar that defines and displays a list of components accessible by the drawerNav. 
#### Props
```javascript
/**
* @param navigation DrawerNavigator: The react-navigation component. Passed in from the parent component DrawerNav.
*/
```

### TabNav
The navigational component that displays the main screens for the application. Includes a footer with buttons linking to each screen.
#### Props
The navigationState prop used in TabNav is passed in automatically from react-navigation TabNavigator.
```javascript
/**
* @param navigationState NavigationState: The react-navigation navigator's NavigationState prop. Includes .index sub-param
*    which is an integer indicating which of the TabNavigator's tabs is the active one.
* @param navigation TabNavigator: The navigation component.
*/
```

### Head
The header component which is displayed on most screens in the application. Displays the title of the screen and a menu button which opens the DrawerNavigator.
#### Props
```javascript
/**
* @param title String: The title of the screen, displayed in the header
* @param navigation TabNavigator: The navigation component.
*/
```

### Profile 
Displays a list of text and icons in a ?x2 scrolling list of squares. Each each text/icon pair has one square.
#### Props
```javascript
/**
* @param navigation TabNavigator: The navigation component. From the parent component TabNav (which has access to DrawerNav).
*/
```
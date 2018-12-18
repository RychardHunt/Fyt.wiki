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
* 'modalVisible' -Determines whether the modal to edit workouts is visible

#### Methods
* 'displayModal' - Code that toggles the modal view on and off
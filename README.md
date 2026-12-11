# Workout Tracker

## Description

I created a workout tracker for people who go to the gym and want to keep track of their exercises and progress.

Users can add, edit, delete, and filter their workouts by date. The application also displays the total number of workouts and total training volume. Each user can only see their own workouts when logged in.

## Database Structure

I used Firebase Firestore with a collection called `workouts`.

Fields:
- exercise (string)
- weight (number)
- sets (number)
- reps (number)
- date (string)
- userId (string)
  
## Test Accounts

Two test accounts were created to test the login system and make sure users can only see their own workouts.

- Test User 1: ashton@jmu.edu password: ashton123
- Test User 2 (doesn't have any workouts logged to show user login matters): test@jmu.edu password: test123

Login information will be provided with the Canvas submission.
## Technologies Used

HTML, CSS, JavaScript, Firebase, and GitHub Pages.

## How to Use

Log in, enter the workout information, and click Add Workout. Workouts can be edited or deleted from the workout history. All workouts are saved in Firebase.

## Application Link

https://bramblac.github.io/Workout_Tracker/workout_login.html


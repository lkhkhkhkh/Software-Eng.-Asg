# VitalTrack Smart BMI Tracker – State Diagram

## Purpose
This state diagram describes the different states of a user's session and how the system responds to user actions.

## States and Transitions

1. **Logged Out**
   - Initial state when the user has not signed in.
   - User can choose to register or log in.

2. **Registering**
   - User is entering registration details.
   - If registration is successful, the system moves to the Logged In state.
   - If registration fails, the system remains in the registration process.

3. **Logging In**
   - User submits their login credentials.
   - If authentication succeeds, the system moves to Logged In.
   - If authentication fails, the system returns to Logged Out.

4. **Logged In**
   - User has successfully accessed their account.
   - User can view the dashboard, calculate BMI, view history, manage profile or manage settings.

5. **Calculating BMI**
   - User enters weight and height.
   - System validates the values and calculates BMI.
   - Once calculated, the system displays the result.

6. **BMI Result Displayed**
   - The calculated BMI result is shown.
   - User can choose to save the reading or return to the dashboard.

7. **Saving BMI Reading**
   - System stores the BMI reading in the database.
   - If successful, the system returns to the Logged In state.
   - If saving fails, the system displays an error and allows the user to retry.

8. **Viewing BMI History**
   - System retrieves and displays the user's saved BMI readings.
   - User can select a reading for deletion or return to the dashboard.

9. **Deleting BMI Reading**
   - User selects a saved reading and confirms deletion.
   - System deletes the selected reading.
   - The updated history is displayed.

10. **Logged Out (End of Session)**
    - User chooses to log out.
    - The system ends the authenticated session and returns to the Logged Out state.

## Simplified State Flow

Initial → Logged Out

Logged Out → Registering → Logged In

Logged Out → Logging In → Logged In

Logging In → Logged Out (if authentication fails)

Logged In → Calculating BMI → BMI Result Displayed

BMI Result Displayed → Saving BMI Reading → Logged In

Logged In → Viewing BMI History → Logged In

Viewing BMI History → Deleting BMI Reading → Viewing BMI History

Logged In → Logged Out (when user logs out)

## UML Symbols
- Filled circle: Initial state
- Rounded rectangle: State
- Arrow: Transition
- Bullseye circle: Final state


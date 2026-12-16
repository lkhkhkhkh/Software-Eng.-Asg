# VitalTrack Smart BMI Tracker – Sequence Diagrams

## 1. User Registration Sequence Diagram

**Participants:**
- User
- VitalTrack System
- Supabase Authentication

**Sequence of Events:**
1. User opens the registration page.
2. VitalTrack System displays the registration form.
3. User enters registration details.
4. User submits the registration form.
5. VitalTrack System validates the entered information.
6. VitalTrack System sends the registration request to Supabase Authentication.
7. Supabase Authentication processes the request.
8. Supabase Authentication returns the registration result.
9. VitalTrack System displays a success message or an error message to the user.

## 2. User Login Sequence Diagram

**Participants:**
- User
- VitalTrack System
- Supabase Authentication

**Sequence of Events:**
1. User opens the login page.
2. VitalTrack System displays the login form.
3. User enters email and password.
4. User submits the login form.
5. VitalTrack System sends the login request to Supabase Authentication.
6. Supabase Authentication verifies the credentials.
7. Supabase Authentication returns the authentication result.
8. If successful, VitalTrack System opens the user's dashboard.
9. If unsuccessful, VitalTrack System displays an error message.

## 3. Calculate and Save BMI Sequence Diagram

**Participants:**
- User
- VitalTrack System
- Supabase Database

**Sequence of Events:**
1. User opens the BMI calculator.
2. VitalTrack System displays the calculator form.
3. User enters weight and height.
4. User requests BMI calculation.
5. VitalTrack System validates the entered values.
6. VitalTrack System calculates BMI using weight (kg) / height (m)².
7. VitalTrack System displays the BMI result.
8. User selects the option to save the reading.
9. VitalTrack System sends the BMI reading to the Supabase Database.
10. Supabase Database stores the reading under the authenticated user's account.
11. Supabase Database returns a confirmation.
12. VitalTrack System informs the user that the reading was saved.

## 4. Delete BMI Reading Sequence Diagram

**Participants:**
- User
- VitalTrack System
- Supabase Database

**Sequence of Events:**
1. User opens the BMI history page.
2. VitalTrack System retrieves the user's saved readings from Supabase Database.
3. Supabase Database returns the readings.
4. VitalTrack System displays the BMI history.
5. User selects a reading to delete.
6. VitalTrack System asks the user to confirm deletion.
7. User confirms the deletion.
8. VitalTrack System sends a delete request to Supabase Database.
9. Supabase Database checks the applicable access permissions and deletes the selected reading if authorized.
10. Supabase Database returns the result.
11. VitalTrack System refreshes the history and displays the updated readings.

**Alternative Flow:** If the user cancels deletion, no delete request is sent and the reading remains saved.

## Notes
These sequence descriptions follow the planned VitalTrack architecture using React, Supabase Authentication and Supabase/PostgreSQL. They describe the intended interactions and should be represented as UML sequence diagrams in the final design.

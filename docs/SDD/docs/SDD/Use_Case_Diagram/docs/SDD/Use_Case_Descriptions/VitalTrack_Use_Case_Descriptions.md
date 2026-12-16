# VitalTrack Smart BMI Tracker
## Use Case Descriptions

### 1. Register Account
**Actor:** User

**Description:** Allows a new user to create a VitalTrack account.

**Preconditions:** The user does not already have an account.

**Main Flow:**
1. The user opens the registration page.
2. The user enters the required registration details.
3. The system validates the information.
4. The system creates the user's account.
5. The system confirms successful registration.

**Postcondition:** The user has a registered account.

### 2. Login
**Actor:** User

**Description:** Allows a registered user to access their account.

**Preconditions:** The user has an existing account.

**Main Flow:**
1. The user opens the login page.
2. The user enters their login credentials.
3. The system verifies the credentials.
4. The system grants access to the account.
5. The system displays the dashboard.

**Alternative Flow:** If the credentials are incorrect, the system displays an error message.

**Postcondition:** The user is logged in.

### 3. View Dashboard
**Actor:** User

**Description:** Allows the user to view the main dashboard and their BMI information.

**Preconditions:** The user is logged in.

**Main Flow:**
1. The user opens the dashboard.
2. The system retrieves the user's available BMI information.
3. The system displays the relevant BMI information and dashboard summary.

**Postcondition:** The user can view their dashboard.

### 4. Calculate BMI
**Actor:** User

**Description:** Allows the user to calculate their Body Mass Index (BMI).

**Preconditions:** The user is logged in.

**Main Flow:**
1. The user opens the BMI calculator.
2. The user enters their weight and height.
3. The system validates the entered values.
4. The system calculates BMI using the formula: BMI = weight (kg) / height (m)².
5. The system displays the calculated BMI result.

**Alternative Flow:** If the entered values are invalid, the system displays an error message.

**Postcondition:** The BMI result is displayed to the user.

### 5. Save BMI Reading
**Actor:** User

**Description:** Allows the user to save a calculated BMI reading for future reference.

**Preconditions:** The user is logged in and has a calculated BMI result.

**Main Flow:**
1. The user chooses to save the BMI result.
2. The system stores the BMI reading under the user's account.
3. The system confirms that the reading has been saved.

**Postcondition:** The BMI reading is stored and available in the user's history.

### 6. View BMI History
**Actor:** User

**Description:** Allows the user to view previously saved BMI readings.

**Preconditions:** The user is logged in.

**Main Flow:**
1. The user opens the BMI history page.
2. The system retrieves the user's saved BMI readings.
3. The system displays the available readings.

**Alternative Flow:** If no readings are available, the system displays an appropriate message.

**Postcondition:** The user can view their saved BMI history.

### 7. Delete BMI Reading
**Actor:** User

**Description:** Allows the user to delete a previously saved BMI reading.

**Preconditions:** The user is logged in and has at least one saved BMI reading.

**Main Flow:**
1. The user opens the BMI history page.
2. The user selects a reading to delete.
3. The system requests confirmation.
4. The user confirms the deletion.
5. The system deletes the selected reading.
6. The system updates the displayed history.

**Alternative Flow:** If the user cancels the deletion, the reading remains saved.

**Postcondition:** The selected reading is deleted from the user's history.

### 8. Manage Profile
**Actor:** User

**Description:** Allows the user to view and manage their profile information.

**Preconditions:** The user is logged in.

**Main Flow:**
1. The user opens the profile page.
2. The system displays the user's profile information.
3. The user makes changes to editable profile details.
4. The user saves the changes.
5. The system updates the profile information.

**Postcondition:** The user's profile information is updated if changes were saved.

### 9. Manage Settings
**Actor:** User

**Description:** Allows the user to view and manage available application settings.

**Preconditions:** The user is logged in.

**Main Flow:**
1. The user opens the settings page.
2. The system displays the available settings.
3. The user selects or changes an available setting.
4. The system saves the changes where applicable.

**Postcondition:** The selected settings are updated where applicable.

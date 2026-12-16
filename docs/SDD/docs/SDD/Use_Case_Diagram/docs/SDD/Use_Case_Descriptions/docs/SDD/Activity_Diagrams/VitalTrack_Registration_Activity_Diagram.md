# VitalTrack – Registration Activity Diagram

## Purpose
This activity diagram describes the steps followed when a new user registers for a VitalTrack account.

## Activity Flow

1. **Start**
2. User opens the registration page.
3. System displays the registration form.
4. User enters the required registration details.
5. System validates the entered information.
6. **Decision: Are the details valid?**
   - **No:** System displays an error message → User corrects the details → System validates again.
   - **Yes:** System proceeds to create the account.
7. System creates the user's account.
8. System displays a successful registration message.
9. **End**

## Diagram Guide

Use these UML activity diagram symbols:

- Filled circle: Start
- Rounded rectangle: Activity or action
- Diamond: Decision
- Arrow: Direction of flow
- Bullseye circle: End

## Flowchart Layout

Start  
↓  
Open Registration Page  
↓  
Display Registration Form  
↓  
Enter Registration Details  
↓  
Validate Details  
↓  
◇ Are Details Valid?

**NO →** Display Error Message → Correct Details → Return to Validate Details

**YES →** Create User Account → Display Success Message → End

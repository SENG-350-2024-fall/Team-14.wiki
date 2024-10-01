## Milestone Summary
This project is an emergency department triaging tool to reduce unnecessary load on hospitals. This tool will help patients understand the load on emergency departments in their area, as well as determine whether they should actually go to the emergency room. The patient will either be told to stay home, to come in for physical triage or to seek some other care such as the help of a general practitioner or over the counter medication.

## Textual Descriptions


<table>
  <tr>
   <td><strong>Use Case #1</strong>
   </td>
   <td colspan="2" >View Virtual Queue
   </td>
  </tr>
  <tr>
   <td><strong>Goal in Context</strong>
   </td>
   <td colspan="2" >Allow a healthcare professional to view overall load and members of the virtual ED queue.
   </td>
  </tr>
  <tr>
   <td><strong>Scope & Level</strong>
   </td>
   <td colspan="2" >Primary Task
   </td>
  </tr>
  <tr>
   <td><strong>Preconditions</strong>
   </td>
   <td colspan="2" >
<ul>

<li>ED queue exists

<li>Patient is registered

<li>Healthcare professional is logged in
</li>
</ul>
   </td>
  </tr>
  <tr>
   <td><strong>Success End Condition</strong>
   </td>
   <td colspan="2" >Virtual Queue contents are displayed to the user.
   </td>
  </tr>
  <tr>
   <td><strong>Primary, Second Actors</strong>
   </td>
   <td colspan="2" >Emergency Doctor, General Practitioner, Nurse
   </td>
  </tr>
  <tr>
   <td><strong>Trigger</strong>
   </td>
   <td colspan="2" >User selects view virtual queue button
   </td>
  </tr>
  <tr>
   <td><strong>DESCRIPTION</strong>
   </td>
   <td><strong>Step</strong>
   </td>
   <td><strong>Action</strong>
   </td>
  </tr>
  <tr>
   <td>
   </td>
   <td>1
   </td>
   <td>User selects “View Virtual Queue Button” for some ED
   </td>
  </tr>
  <tr>
   <td>
   </td>
   <td>2
   </td>
   <td>Queue is displayed, patients and ED load is displayed
   </td>
  </tr>
  <tr>
   <td><strong>EXTENSIONS</strong>
   </td>
   <td><strong>Step</strong>
   </td>
   <td><strong>Branching Action</strong>
   </td>
  </tr>
  <tr>
   <td>
   </td>
   <td>2a
   </td>
   <td>User selects some patient in the queue to view their info
   </td>
  </tr>
</table>



<table>
  <tr>
   <td><strong>Use Case #2</strong>
   </td>
   <td colspan="2" >View Patient Time
   </td>
  </tr>
  <tr>
   <td><strong>Goal in Context</strong>
   </td>
   <td colspan="2" >Any patient can view their own position in the queue and the wait time specific to them.
   </td>
  </tr>
  <tr>
   <td><strong>Scope & Level</strong>
   </td>
   <td colspan="2" >Primary Task
   </td>
  </tr>
  <tr>
   <td><strong>Preconditions</strong>
   </td>
   <td colspan="2" >
<ul>

<li>Queue exists

<li>Patient is registered

<li>Patient is logged in
</li>
</ul>
   </td>
  </tr>
  <tr>
   <td><strong>Success End Condition</strong>
   </td>
   <td colspan="2" >The specified user can view their wait time.
   </td>
  </tr>
  <tr>
   <td><strong>Primary, Second Actors</strong>
   </td>
   <td colspan="2" >Patient
   </td>
  </tr>
  <tr>
   <td><strong>Trigger</strong>
   </td>
   <td colspan="2" >
<ul>

<li>Patient selects the Enter Virtual Triage button
</li>
</ul>
   </td>
  </tr>
  <tr>
   <td><strong>DESCRIPTION</strong>
   </td>
   <td><strong>Step</strong>
   </td>
   <td><strong>Action</strong>
   </td>
  </tr>
  <tr>
   <td>
   </td>
   <td>1
   </td>
   <td>Patient selects the Enter Virtual Triage button
   </td>
  </tr>
  <tr>
   <td>
   </td>
   <td>2
   </td>
   <td>User can see their wait time at the hospital they’re registered at.
   </td>
  </tr>
</table>



<table>
  <tr>
   <td><strong>Use Case #3</strong>
   </td>
   <td colspan="2" >View Patient Information
   </td>
  </tr>
  <tr>
   <td><strong>Goal in Context</strong>
   </td>
   <td colspan="2" >Healthcare professional can see user’s background information.
   </td>
  </tr>
  <tr>
   <td><strong>Scope & Level</strong>
   </td>
   <td colspan="2" >Primary Task
   </td>
  </tr>
  <tr>
   <td><strong>Preconditions</strong>
   </td>
   <td colspan="2" >
<ul>

<li>Patients are in the queue

<li>Healthcare professional is logged in
</li>
</ul>
   </td>
  </tr>
  <tr>
   <td><strong>Success End Condition</strong>
   </td>
   <td colspan="2" >The correct user’s information is displayed on screen.
   </td>
  </tr>
  <tr>
   <td><strong>Primary, Second Actors</strong>
   </td>
   <td colspan="2" >Emergency Doctor, General Practitioner, Nurse
   </td>
  </tr>
  <tr>
   <td><strong>Trigger</strong>
   </td>
   <td colspan="2" >Healthcare professional searches for a patient.
   </td>
  </tr>
  <tr>
   <td><strong>DESCRIPTION</strong>
   </td>
   <td><strong>Step</strong>
   </td>
   <td><strong>Action</strong>
   </td>
  </tr>
  <tr>
   <td>
   </td>
   <td>1
   </td>
   <td>User enters a patients name into search bar.
   </td>
  </tr>
  <tr>
   <td>
   </td>
   <td>2
   </td>
   <td>User selects correct patient from dropdown list.
   </td>
  </tr>
  <tr>
   <td>
   </td>
   <td>3
   </td>
   <td>User is presented with correct patient’s information
   </td>
  </tr>
  <tr>
   <td><strong>SUB-VARIATIONS</strong>
   </td>
   <td>
   </td>
   <td><strong>Branching Action</strong>
   </td>
  </tr>
  <tr>
   <td>
   </td>
   <td>1
   </td>
   <td>User may also enter:<br>
- Birthday<br>
- PHN<br>
- Address
   </td>
  </tr>
  <tr>
   <td>
   </td>
   <td>2
   </td>
   <td>User may also:<br>
- Hit Enter<br>
- Use arrows to select patient from dropdown list
   </td>
  </tr>
</table>



<table>
  <tr>
   <td><strong>Use Case #4</strong>
   </td>
   <td colspan="2" >Register Account
   </td>
  </tr>
  <tr>
   <td><strong>Goal in Context</strong>
   </td>
   <td colspan="2" >Users can create an account for the Mister Ed system.
   </td>
  </tr>
  <tr>
   <td><strong>Scope & Level</strong>
   </td>
   <td colspan="2" >Primary Task
   </td>
  </tr>
  <tr>
   <td><strong>Preconditions</strong>
   </td>
   <td colspan="2" >
<ul>

<li>User does not have an existing account.
</li>
</ul>
   </td>
  </tr>
  <tr>
   <td><strong>Success End Condition</strong>
   </td>
   <td colspan="2" >
<ul>

<li>Patients will receive an email or text confirmation that their account has been created. 

<li>Patients can now login to their account.
</li>
</ul>
   </td>
  </tr>
  <tr>
   <td><strong>Primary, Second Actors</strong>
   </td>
   <td colspan="2" >Patient
   </td>
  </tr>
  <tr>
   <td><strong>Trigger</strong>
   </td>
   <td colspan="2" >Patient clicks the “Register” button. 
   </td>
  </tr>
  <tr>
   <td><strong>DESCRIPTION</strong>
   </td>
   <td><strong>Step</strong>
   </td>
   <td><strong>Action</strong>
   </td>
  </tr>
  <tr>
   <td>
   </td>
   <td>1
   </td>
   <td>Patient opens the Mister Ed application.
   </td>
  </tr>
  <tr>
   <td>
   </td>
   <td>2
   </td>
   <td>Patient can see the “Log in” or “Register” options.
   </td>
  </tr>
  <tr>
   <td>
   </td>
   <td>3
   </td>
   <td>Patient clicks the “Register” button.
   </td>
  </tr>
  <tr>
   <td><strong>EXTENSIONS</strong>
   </td>
   <td><strong>Step</strong>
   </td>
   <td><strong>Branching Action</strong>
   </td>
  </tr>
  <tr>
   <td>
   </td>
   <td>3a
   </td>
   <td>Patient fills out all required information needed to create an account.
   </td>
  </tr>
  <tr>
   <td>
   </td>
   <td>3b
   </td>
   <td>Patient confirms and submits their information. An account has been created.
   </td>
  </tr>
  <tr>
   <td>
   </td>
   <td>3c
   </td>
   <td>Patient is sent a confirmation email.
   </td>
  </tr>
  <tr>
   <td><strong>SUB-VARIATIONS</strong>
   </td>
   <td>
   </td>
   <td><strong>Branching Action</strong>
   </td>
  </tr>
  <tr>
   <td>
   </td>
   <td>3a
   </td>
   <td>
<ul>

<li>Patient fills out information regarding: Name, birthday, address, healthcare number, family doctor, phone number, email, important medical history, etc. 

<li>Patient creates a username and password.
</li>
</ul>
   </td>
  </tr>
  <tr>
   <td>
   </td>
   <td>3c
   </td>
   <td>Patient can receive their registration confirmation by: Text or email
   </td>
  </tr>
</table>



<table>
  <tr>
   <td><strong>Use Case #5</strong>
   </td>
   <td colspan="2" >Log in
   </td>
  </tr>
  <tr>
   <td><strong>Goal in Context</strong>
   </td>
   <td colspan="2" >Users can log into their account to use the application.
   </td>
  </tr>
  <tr>
   <td><strong>Scope & Level</strong>
   </td>
   <td colspan="2" >Primary Task
   </td>
  </tr>
  <tr>
   <td><strong>Preconditions</strong>
   </td>
   <td colspan="2" >
<ul>

<li>User has an existing account.
</li>
</ul>
   </td>
  </tr>
  <tr>
   <td><strong>Success End Condition</strong>
   </td>
   <td colspan="2" >
<ul>

<li>Patients now have access to their account within the Mister Ed application. 

<li>Patients can see their account information and register for a virtual triage.
</li>
</ul>
   </td>
  </tr>
  <tr>
   <td><strong>Primary, Second Actors</strong>
   </td>
   <td colspan="2" >Patient, Nurse, General Practitioner, Emergency Doctor, Admin
   </td>
  </tr>
  <tr>
   <td><strong>Trigger</strong>
   </td>
   <td colspan="2" >User clicks the “Log in” button. 
   </td>
  </tr>
  <tr>
   <td><strong>DESCRIPTION</strong>
   </td>
   <td><strong>Step</strong>
   </td>
   <td><strong>Action</strong>
   </td>
  </tr>
  <tr>
   <td>
   </td>
   <td>1
   </td>
   <td>User opens the Mister Ed application.
   </td>
  </tr>
  <tr>
   <td>
   </td>
   <td>2
   </td>
   <td>User can see the “Log in” or “Register” options.
   </td>
  </tr>
  <tr>
   <td>
   </td>
   <td>3
   </td>
   <td>User clicks the “Log in” button.
   </td>
  </tr>
  <tr>
   <td><strong>EXTENSIONS</strong>
   </td>
   <td><strong>Step</strong>
   </td>
   <td><strong>Branching Action</strong>
   </td>
  </tr>
  <tr>
   <td>
   </td>
   <td>3a
   </td>
   <td>System prompts the user to enter their username and password.
   </td>
  </tr>
</table>



<table>
  <tr>
   <td><strong>Use Case #6</strong>
   </td>
   <td colspan="2" >Log out
   </td>
  </tr>
  <tr>
   <td><strong>Goal in Context</strong>
   </td>
   <td colspan="2" >Users can log out of their account.
   </td>
  </tr>
  <tr>
   <td><strong>Scope & Level</strong>
   </td>
   <td colspan="2" >Primary Task
   </td>
  </tr>
  <tr>
   <td><strong>Preconditions</strong>
   </td>
   <td colspan="2" >
<ul>

<li>User has an existing account.

<li>User in already logged into their account
</li>
</ul>
   </td>
  </tr>
  <tr>
   <td><strong>Success End Condition</strong>
   </td>
   <td colspan="2" >
<ul>

<li>“You are signed out.” appears on screen.
</li>
</ul>
   </td>
  </tr>
  <tr>
   <td><strong>Primary, Second Actors</strong>
   </td>
   <td colspan="2" >Patient, Nurse, General Practitioner, Emergency Doctor, Admin
   </td>
  </tr>
  <tr>
   <td><strong>Trigger</strong>
   </td>
   <td colspan="2" >User clicks the “Log Out” button. 
   </td>
  </tr>
  <tr>
   <td><strong>DESCRIPTION</strong>
   </td>
   <td><strong>Step</strong>
   </td>
   <td><strong>Action</strong>
   </td>
  </tr>
  <tr>
   <td>
   </td>
   <td>1
   </td>
   <td>User clicks the “Log Out” button.
   </td>
  </tr>
  <tr>
   <td><strong>EXTENSIONS</strong>
   </td>
   <td><strong>Step</strong>
   </td>
   <td><strong>Branching Action</strong>
   </td>
  </tr>
  <tr>
   <td>
   </td>
   <td>1a
   </td>
   <td>“You are signed out.” appears on screen.
   </td>
  </tr>
</table>



<table>
  <tr>
   <td><strong>Use Case #7</strong>
   </td>
   <td colspan="2" >Enter Virtual Triage
   </td>
  </tr>
  <tr>
   <td><strong>Goal in Context</strong>
   </td>
   <td colspan="2" >Users enter into virtual triage.
   </td>
  </tr>
  <tr>
   <td><strong>Scope & Level</strong>
   </td>
   <td colspan="2" >Primary Task
   </td>
  </tr>
  <tr>
   <td><strong>Preconditions</strong>
   </td>
   <td colspan="2" >
<ul>

<li>Patient is logged into their Mister Ed account.
</li>
</ul>
   </td>
  </tr>
  <tr>
   <td><strong>Success End Condition</strong>
   </td>
   <td colspan="2" >
<ul>

<li>Patient is successfully registered for virtual triage. When it is the patient’s turn in the queue, a healthcare professional will assess their symptoms. 
</li>
</ul>
   </td>
  </tr>
  <tr>
   <td><strong>Primary, Second Actors</strong>
   </td>
   <td colspan="2" >Patient, Nurse
   </td>
  </tr>
  <tr>
   <td><strong>Trigger</strong>
   </td>
   <td colspan="2" >Patient clicks the “Enter Virtual Triage” button.
   </td>
  </tr>
  <tr>
   <td><strong>DESCRIPTION</strong>
   </td>
   <td><strong>Step</strong>
   </td>
   <td><strong>Action</strong>
   </td>
  </tr>
  <tr>
   <td>
   </td>
   <td>1
   </td>
   <td>Patient clicks “Enter Virtual Triage”.
   </td>
  </tr>
  <tr>
   <td>
   </td>
   <td>2
   </td>
   <td>Patients will be prompted to describe the current symptoms they are experiencing and the reason for entering the virtual triage.
   </td>
  </tr>
  <tr>
   <td>
   </td>
   <td>3
   </td>
   <td>Patient officially enters the queue.
   </td>
  </tr>
  <tr>
   <td><strong>EXTENSIONS</strong>
   </td>
   <td><strong>Step</strong>
   </td>
   <td><strong>Branching Action</strong>
   </td>
  </tr>
  <tr>
   <td>
   </td>
   <td>3a
   </td>
   <td>A nurse will assess the patient’s symptoms and reasoning for wanting to visit an ED. 
   </td>
  </tr>
  <tr>
   <td>
   </td>
   <td>3b
   </td>
   <td>The nurse will decide whether they should come to visit an ED or follow another course of action.
   </td>
  </tr>
  <tr>
   <td><strong>SUB-VARIATIONS</strong>
   </td>
   <td>
   </td>
   <td><strong>Branching Action</strong>
   </td>
  </tr>
  <tr>
   <td>
   </td>
   <td>2
   </td>
   <td>Patients may be asked to fill out the following information: Concerning symptoms, reason for entering the virtual triage, update their medical history and medications.
   </td>
  </tr>
  <tr>
   <td>
   </td>
   <td>3b
   </td>
   <td>If the healthcare professional believes that the patient should follow another course of action, they can make a recommendation: visit a primary care clinic (General Practitioner), take an over-the-counter medication, or contact a nurse
   </td>
  </tr>
</table>



<table>
  <tr>
   <td><strong>Use Case #8</strong>
   </td>
   <td colspan="2" >Register Employee Account
   </td>
  </tr>
  <tr>
   <td><strong>Goal in Context</strong>
   </td>
   <td colspan="2" >Administrator creates a new employee account
   </td>
  </tr>
  <tr>
   <td><strong>Scope & Level</strong>
   </td>
   <td colspan="2" >Primary Task
   </td>
  </tr>
  <tr>
   <td><strong>Preconditions</strong>
   </td>
   <td colspan="2" >
<ul>

<li>Admin user is logged in

<li>Employee personal information is known
</li>
</ul>
   </td>
  </tr>
  <tr>
   <td><strong>Success End Condition</strong>
   </td>
   <td colspan="2" >
<ul>

<li>A new employee account exists
</li>
</ul>
   </td>
  </tr>
  <tr>
   <td><strong>Primary, Second Actors</strong>
   </td>
   <td colspan="2" >Admin, Employee (Emergency Doctor, Medical Practitioner or Nurse)
   </td>
  </tr>
  <tr>
   <td><strong>Trigger</strong>
   </td>
   <td colspan="2" >Admin clicks “Create Employee Account”
   </td>
  </tr>
  <tr>
   <td><strong>DESCRIPTION</strong>
   </td>
   <td><strong>Step</strong>
   </td>
   <td><strong>Action</strong>
   </td>
  </tr>
  <tr>
   <td>
   </td>
   <td>1
   </td>
   <td>Admin clicks “Create Employee Account”
   </td>
  </tr>
  <tr>
   <td>
   </td>
   <td>2
   </td>
   <td>Admin fills out employee information such as: full name, date of Birth, employee ID, employee position, email, phone number, etc.
   </td>
  </tr>
  <tr>
   <td>
   </td>
   <td>3
   </td>
   <td>Admin chooses a username and password for the new account
   </td>
  </tr>
  <tr>
   <td>
   </td>
   <td>4
   </td>
   <td>Admin clicks “Create Account”
   </td>
  </tr>
</table>



<table>
  <tr>
   <td><strong>Use Case #9</strong>
   </td>
   <td colspan="2" >Delete Employee Account
   </td>
  </tr>
  <tr>
   <td><strong>Goal in Context</strong>
   </td>
   <td colspan="2" >Administrator deletes an existing employee account
   </td>
  </tr>
  <tr>
   <td><strong>Scope & Level</strong>
   </td>
   <td colspan="2" >Primary Task
   </td>
  </tr>
  <tr>
   <td><strong>Preconditions</strong>
   </td>
   <td colspan="2" >
<ul>

<li>Admin user is logged in

<li>The employee account exists
</li>
</ul>
   </td>
  </tr>
  <tr>
   <td><strong>Success End Condition</strong>
   </td>
   <td colspan="2" >
<ul>

<li>The desired employee account no longer exists
</li>
</ul>
   </td>
  </tr>
  <tr>
   <td><strong>Primary, Second Actors</strong>
   </td>
   <td colspan="2" >Admin, Employee (Emergency Doctor, Medical Practitioner or Nurse)
   </td>
  </tr>
  <tr>
   <td><strong>Trigger</strong>
   </td>
   <td colspan="2" >An employee account needs to be deleted
   </td>
  </tr>
  <tr>
   <td><strong>DESCRIPTION</strong>
   </td>
   <td><strong>Step</strong>
   </td>
   <td><strong>Action</strong>
   </td>
  </tr>
  <tr>
   <td>
   </td>
   <td>1
   </td>
   <td>Admin selects “View Employee Accounts”
   </td>
  </tr>
  <tr>
   <td>
   </td>
   <td>2
   </td>
   <td>Admin selects an employee account
   </td>
  </tr>
  <tr>
   <td>
   </td>
   <td>3
   </td>
   <td>Admin selects “Delete Account”
   </td>
  </tr>
  <tr>
   <td>
   </td>
   <td>4
   </td>
   <td>Admin confirms the action
   </td>
  </tr>
  <tr>
   <td><strong>SUB-VARIATIONS</strong>
   </td>
   <td>
   </td>
   <td><strong>Branching Action</strong>
   </td>
  </tr>
  <tr>
   <td>
   </td>
   <td>4a
   </td>
   <td>Admin can cancel deletion
   </td>
  </tr>
</table>



<table>
  <tr>
   <td><strong>Use Case #10</strong>
   </td>
   <td colspan="2" >Edit Employee Account
   </td>
  </tr>
  <tr>
   <td><strong>Goal in Context</strong>
   </td>
   <td colspan="2" >Admin edits the details of an employee account
   </td>
  </tr>
  <tr>
   <td><strong>Scope & Level</strong>
   </td>
   <td colspan="2" >Primary Task
   </td>
  </tr>
  <tr>
   <td><strong>Preconditions</strong>
   </td>
   <td colspan="2" >
<ul>

<li>Admin user is logged in

<li>The employee account exists
</li>
</ul>
   </td>
  </tr>
  <tr>
   <td><strong>Success End Condition</strong>
   </td>
   <td colspan="2" >
<ul>

<li>The employee account has the updated account details
</li>
</ul>
   </td>
  </tr>
  <tr>
   <td><strong>Primary, Second Actors</strong>
   </td>
   <td colspan="2" >Admin, Employee (Emergency Doctor, Medical Practitioner or Nurse)
   </td>
  </tr>
  <tr>
   <td><strong>Trigger</strong>
   </td>
   <td colspan="2" >An employee account needs to be modified
   </td>
  </tr>
  <tr>
   <td><strong>DESCRIPTION</strong>
   </td>
   <td><strong>Step</strong>
   </td>
   <td><strong>Action</strong>
   </td>
  </tr>
  <tr>
   <td>
   </td>
   <td>1
   </td>
   <td>Admin selects “View Employee Accounts”
   </td>
  </tr>
  <tr>
   <td>
   </td>
   <td>2
   </td>
   <td>Admin selects an account
   </td>
  </tr>
  <tr>
   <td>
   </td>
   <td>3
   </td>
   <td>Admin selects “Edit Account”
   </td>
  </tr>
  <tr>
   <td>
   </td>
   <td>4
   </td>
   <td>Admin updates the account details
   </td>
  </tr>
  <tr>
   <td>
   </td>
   <td>5
   </td>
   <td>Admin selects “Save Changes”
   </td>
  </tr>
  <tr>
   <td>
   </td>
   <td>6
   </td>
   <td>Admin confirms the action
   </td>
  </tr>
  <tr>
   <td><strong>SUB-VARIATIONS</strong>
   </td>
   <td>
   </td>
   <td><strong>Branching Action</strong>
   </td>
  </tr>
  <tr>
   <td>
   </td>
   <td>1
   </td>
   <td>Employee can change their password
   </td>
  </tr>
</table>



<table>
  <tr>
   <td><strong>Use Case #11</strong>
   </td>
   <td colspan="2" >View emergency department wait time
   </td>
  </tr>
  <tr>
   <td><strong>Goal in Context</strong>
   </td>
   <td colspan="2" >Nurse views the emergency department wait time for all hospitals in the area
   </td>
  </tr>
  <tr>
   <td><strong>Scope & Level</strong>
   </td>
   <td colspan="2" >Primary Task
   </td>
  </tr>
  <tr>
   <td><strong>Preconditions</strong>
   </td>
   <td colspan="2" >
<ul>

<li>Nurse user is logged in
</li>
</ul>
   </td>
  </tr>
  <tr>
   <td><strong>Success End Condition</strong>
   </td>
   <td colspan="2" >
<ul>

<li>The nurse knows the emergency wait times for all of the hospitals in the area
</li>
</ul>
   </td>
  </tr>
  <tr>
   <td><strong>Primary, Second Actors</strong>
   </td>
   <td colspan="2" >Nurse, Emergency Doctor
   </td>
  </tr>
  <tr>
   <td><strong>Trigger</strong>
   </td>
   <td colspan="2" >The nurse has just finished reading a virtual triage
   </td>
  </tr>
  <tr>
   <td><strong>DESCRIPTION</strong>
   </td>
   <td><strong>Step</strong>
   </td>
   <td><strong>Action</strong>
   </td>
  </tr>
  <tr>
   <td>
   </td>
   <td>1
   </td>
   <td>Nurse selects view emergency wait times
   </td>
  </tr>
  <tr>
   <td>
   </td>
   <td>2
   </td>
   <td>Nurse views the wait times
   </td>
  </tr>
</table>



<table>
  <tr>
   <td><strong>Use Case #12</strong>
   </td>
   <td colspan="2" >Notify patient
   </td>
  </tr>
  <tr>
   <td><strong>Goal in Context</strong>
   </td>
   <td colspan="2" >Nurse notifies the patient that the emergency room is ready for them
   </td>
  </tr>
  <tr>
   <td><strong>Scope & Level</strong>
   </td>
   <td colspan="2" >Primary Task
   </td>
  </tr>
  <tr>
   <td><strong>Preconditions</strong>
   </td>
   <td colspan="2" >
<ul>

<li>The nurse is logged in

<li>The patient has completed a virtual triage

<li>The nurse has viewed the virtual triage

<li>The nurse has viewed the emergency wait times
</li>
</ul>
   </td>
  </tr>
  <tr>
   <td><strong>Success End Condition</strong>
   </td>
   <td colspan="2" >
<ul>

<li>The system sends a notification to the patient
</li>
</ul>
   </td>
  </tr>
  <tr>
   <td><strong>Primary, Second Actors</strong>
   </td>
   <td colspan="2" >Nurse
<p>
Patient
   </td>
  </tr>
  <tr>
   <td><strong>Trigger</strong>
   </td>
   <td colspan="2" >A doctor becomes available in the emergency room
   </td>
  </tr>
  <tr>
   <td><strong>DESCRIPTION</strong>
   </td>
   <td><strong>Step</strong>
   </td>
   <td><strong>Action</strong>
   </td>
  </tr>
  <tr>
   <td>
   </td>
   <td>1
   </td>
   <td>Nurse selects the patient at the front of the queue
   </td>
  </tr>
  <tr>
   <td>
   </td>
   <td>2
   </td>
   <td>Nurse selects “Notify Patient”
   </td>
  </tr>
  <tr>
   <td>
   </td>
   <td>3
   </td>
   <td>Patient is removed from the queue
   </td>
  </tr>
  <tr>
   <td><strong>EXTENSIONS</strong>
   </td>
   <td><strong>Step</strong>
   </td>
   <td><strong>Branching Action</strong>
   </td>
  </tr>
  <tr>
   <td>
   </td>
   <td>1
   </td>
   <td>Professional can send notification that the queue has lengthened
   </td>
  </tr>
  <tr>
   <td><strong>SUB-VARIATIONS</strong>
   </td>
   <td>
   </td>
   <td><strong>Branching Action</strong>
   </td>
  </tr>
  <tr>
   <td>
   </td>
   <td>1a
   </td>
   <td>Professional receives a confirmation the notification was sent
   </td>
  </tr>
</table>



<table>
  <tr>
   <td><strong>Use Case #13</strong>
   </td>
   <td colspan="2" >Receive notification
   </td>
  </tr>
  <tr>
   <td><strong>Goal in Context</strong>
   </td>
   <td colspan="2" >Nurse notifies the patient that the emergency room is ready for them
   </td>
  </tr>
  <tr>
   <td><strong>Scope & Level</strong>
   </td>
   <td colspan="2" >Primary Task
   </td>
  </tr>
  <tr>
   <td><strong>Preconditions</strong>
   </td>
   <td colspan="2" >
<ul>

<li>The patient is logged in

<li>The patient has completed a virtual triage

<li>The nurse has viewed the virtual triage

<li>The nurse has viewed the emergency wait times

<li>The nurse has selected “notify patient”
</li>
</ul>
   </td>
  </tr>
  <tr>
   <td><strong>Success End Condition</strong>
   </td>
   <td colspan="2" >
<ul>

<li>The patient is notified that the emergency room is ready for them
</li>
</ul>
   </td>
  </tr>
  <tr>
   <td><strong>Primary, Second Actors</strong>
   </td>
   <td colspan="2" >Nurse
<p>
Patient
   </td>
  </tr>
  <tr>
   <td><strong>Trigger</strong>
   </td>
   <td colspan="2" >A doctor becomes available in the emergency room
   </td>
  </tr>
  <tr>
   <td><strong>DESCRIPTION</strong>
   </td>
   <td><strong>Step</strong>
   </td>
   <td><strong>Action</strong>
   </td>
  </tr>
  <tr>
   <td>
   </td>
   <td>1
   </td>
   <td>The patient views a drop down notification that the emergency room is ready
   </td>
  </tr>
</table>

## Patient Use Case Diagram
![Patient Use Case](https://github.com/user-attachments/assets/aa389956-4fc0-460a-afd3-02d4b6806780)
## Admin Use Case Diagram
![Admin Use Case](https://github.com/user-attachments/assets/885b09e3-75f7-430a-a42c-b026aaeaef35)
## Emergency Doctor Use Case Diagram
![Emergency Doctor](https://github.com/user-attachments/assets/c263cea9-0ce2-4656-8382-743fd2f8ca57)
## Nurse Use Case Diagram
![](https://github.com/SENG-350-2024-fall/Team-2/blob/main/M1/Use%20Case%20Diagrams/Nurse%20Use%20Case%20Diagram.png)
## General Practitioner
![](https://github.com/SENG-350-2024-fall/Team-2/blob/main/M1/Use%20Case%20Diagrams/General%20Practitioner%20Use%20Case.png)

## Contribution Description

Our team includes Liam, Erich, Ashley and Isaac. We each brainstormed use cases for the project, as well as actors to associate with them. We came up with 14, then each member wrote use case descriptions for 3-4 use cases. We then got together and made our 5 use case diagrams, working together to build the diagrams and get them documented and put on the wiki in GitHub.
## Milestone Summary
During this milestone, we documented and Mr. ED, and implemented a frontend login screen supported by a backend database.
## Useful Terms

<table>
  <tr>
   <td><strong>Virtual Triage</strong>
   </td>
   <td colspan="2" >The application which allows nurses to assign priority the registered patients and place them in a priority queue, to be notified when the emergency department is ready to serve them.
   </td>
  </tr>
  <tr>
   <td><strong>VTTicket</strong>
   </td>
   <td colspan="2" >The ticket created when a patient enters the triaging service. Includes relevant personal information and affliction so that nurses can triage them accurately.
   </td>
  </tr>
  <tr>
   <td><strong>VTQueue</strong>
   </td>
   <td colspan="2" >The queue in which VTTickets are stored, and nurses pull out of to assign priority and as a consequence triage.
   </td>
  </tr>
  <tr>
   <td><strong>MedicalTicket</strong>
   </td>
   <td colspan="2" >The object a VTTicket turns into after it's been triaged and assigned a priority by the nurse.
   </td>
  </tr>
  <tr>
   <td><strong>MedicalQueue</strong>
   </td>
   <td colspan="2" >The queue in which MedicalTickets are stored, and doctors pull out of to treat.
   </td>
  </tr>
<table>

## Incremental Construction
Milestone 2: Initial planning and development
Milestone 3: Application development
Milestone 4: Testing and documentation 

## Class Diagram
![image](https://github.com/user-attachments/assets/64125c3c-0f4d-4753-8308-8ada06ff772e)
- A patient includes their personal info. They can register, login, logout, and enter the triage. They create VTTickets, and can be associated with MedicalTickets
- An Admin manages doctor and nurse accounts. They login and logout, and edit medical accounts.
- A Doctor account is created by an Admin. They can address MedicalTickets.
- VTTickets are created when a Patient enters the triage, and belong to VTQueue.
- EmergencyDepartment represents a hospital, and has it's own MTQueue.
- MedicalTickets are triaged VTTickets, have a priorty and belong to an MTQueue. The priority of each ticket is updated every 30 mins.

## Collaboration Diagram
![image](https://github.com/user-attachments/assets/47bd4f9c-cdbb-4097-81d2-4e4ec524d68e)
The patient logs into their account, which is validated against the database. The form is then switched to a register form, where the patient enters their health info, which is then validated. This creates a VTTicket, which is added to the VTQueue. That VTTicket is now triaged by a nurse, who adds a priority, which gives it a position in the MTQueue. Every 30 mins, the priority of each ticket in the queue is incremented and resorted, until a doctor treats the tickets.

## Sequence Diagrams

### Nurse Adds Priority to VTTicket
![image](https://github.com/user-attachments/assets/923f0e3b-91c1-4a37-8826-87765cccfc55)
A nurse accesses the VTQueue, and is served the first ticket in the queue. The nurse then assesses the ticket, assigns it a priority, which turns it into a MedicalTicket, which gets added and sorted into the MedicalQueue. Every 30 mins, the priority of each MedicalTicket in the queue is updated to reflect the passing of time of each injury.

### Patient Enters the Virtual Triage
![image](https://github.com/user-attachments/assets/b9df73b8-bce9-4b4c-b73c-6868e52a8791)
The patient enters their info into a virtual triage form. If their affliction is serious and time sensitive, they are given a notification to get off the application and call 911 immediately. If not, they are added to VTQueue, waiting for a nurse to triage them. If there is a duplicate entry, the entry is rejected.

### Patient appointment
![image](https://github.com/user-attachments/assets/f7a57f42-4dc1-4a8b-9857-0e74f0b9cd95)
When a doctor picks up a ticket, the patient is notified that the department is ready for them.

### Patient register
![image](https://github.com/user-attachments/assets/52f0e635-0194-40a0-9cf2-e83c388a4fe1)
The patient enters their personal info. If any of it is invalid, then they are served an error. If not, this info is added to the database. If there is a duplicate person, then the registration is rejected. If not, the patient is logged in and directed to the landing page.

### User Login
![image](https://github.com/user-attachments/assets/45814831-7a05-4a59-8867-b73b10ab9633)
All users—patients, doctors, nurses, and administrators—can log in to their Mr ED account using their email (as the username) and password. After entering the credentials, the login request is sent to the authentication server, which then retrieves the user information from the database. If the credentials are valid, the user is successfully logged in and the landing page is displayed. If the credentials are invalid, an error message is shown to the user.

## Activity Diagram
![image](https://github.com/user-attachments/assets/0f0191bf-d3ec-4fe2-b62b-af2878265fd8)
The activity diagram displays the process of a patient opening the Mr ED webpage with the intention of seeing an emergency doctor. The patient is first prompted with the question: "Do you have an account?". If the patient does, they are directed to login. Otherwise, they must register an account before proceeding. Next, the patient will be given a virtual triage form to fill. After completing the form, the nurse will review the patient's symptoms and either notify them that they do not need to visit the ER or give their triage a priority, turning it into a medical ticket. This ticket is then inserted into the medical queue in front of all the medical tickets with lower priority. The doctor will then take the medical ticket off the queue when it reaches the front of the line.

## State Machine Diagrams

### Virtual Triage Ticket (VTTicket)
![image](https://github.com/user-attachments/assets/52cf1fe1-8054-4633-a153-6e3081941eca)
A Virtual Triage Ticket (VTTicket) is created when a patient submits a virtual triage form with their symptoms, preferred hospital (based on wait time), and required personal information. Once the VTTicket is created, it is analyzed for key high-risk symptoms. If a high-risk symptom has been identified, the patient is notified to call 911 and the VTTicket is marked as "Processed" and deleted. Otherwise, the VTTicket is added to the end of the Virtual Triage Queue. The VTTicket is marked as "Under Review" when a nurse selects the ticket, reviews the information, and recommends a course of action to the patient. After the course of action is determined, the VTTicket is removed from the VTQueue, marked as "Processed", and deleted. Alternatively, the patient can cancel their VTTicket while waiting in the queue. This removes the ticket from the queue and deletes it. 

### Virtual Triage Queue (VTQueue)
![image](https://github.com/user-attachments/assets/d04a7cbe-484f-4a72-83da-82d1e2fb34c4)
The Virtual Triage Queue is created empty. When a VTTicket is added to the queue, the queue is "Active". A VTTicket is added to the end of the queue. If for any reason the queue is reset, it returns to the empty state. 

### Medical Ticket Queue (MTQueue)
![image](https://github.com/user-attachments/assets/f2923d5e-2abf-460c-b4f6-e7911ec8e8ef)
MTQueue is created empty. When a Medical Ticket is added, it's added in it's proper position, so the queue is sorted. When any more tickets are added, or a doctor treats a ticket, the queue is still sorted. When ticket priorities are updated, the queue is unsorted and must be sorted again, transitioning to unsorted, and then quickly back. If for any reason the queue is reset, it returns to the empty state.

### Medical Ticket
![image](https://github.com/user-attachments/assets/710dd4e4-48e3-44f2-86e2-e22d4a55cf45)
A Medical Ticket is created when a nurse reviews a Virtual Triage Ticket and determines that the patient should visit the ER. Once the Medical Ticket is created, it is added to the Medical Ticket Queue based its priority. The Medical Ticket is marked as "Under Review" when the doctor selects the ticket, reviews the information, and treats the patient. After the patient is treated, the Medical Ticket is removed from the Medial Ticket Queue and deleted.

### Account
![Blank diagram](https://github.com/user-attachments/assets/690d85ae-961a-4721-b20f-edf6fc34b1f5)
An account is created when a user registers with the system. Once created, the account can change between logged in and logged out states. In a logged in state, the user can edit account details while remaining in the logged in state. While, the logged out state does not permit any modifications or actions.

## Data Flow Diagrams
### Level 0
![DFD Level 0](https://github.com/user-attachments/assets/e1fb2e61-a4ec-4234-8cb0-2aa1f444b733)
The Level 0 Data Flow Diagram shows how data is to flow within the general processes in system, these being Accounts, Virtual Triage, Medical Queue, and Appointments. Each actor provides specific information/data to each of the processes as specified in the diagram.

### Level 1
![DFD Level 1](https://github.com/user-attachments/assets/66af69c2-dd9d-4f84-a9f1-6053d1923adb)
The Level 1 Data Flow Diagram shows how data flows within the processes in the system on a lower level. This diagram primarily expands on the Accounts and Virtual Triage processes, providing a more detailed explanation of the differences in information/data sent between actors and processes.

## Entity Relationship Diagram
![image](https://github.com/user-attachments/assets/86b35ab5-24cd-4899-947b-d1c245b90776)

The diagram includes several key entities such as Patient, Doctor, Nurse, Admin, Medical Ticket (MT Ticket), VT Ticket, MT Queue, VT Queue, and Emergency Department. The Patient entity contains attributes like healthNumber, dateOfBirth, and fullName, and is connected to the Medical Ticket entity, indicating that a patient fills out a medical ticket. The Doctor and Nurse entities are linked to the Medical Ticket and VT Ticket entities, representing their roles in treating patients and managing tickets. The Admin entity creates accounts for the system. The queues, VT Queue and MT Queue, manage ticket placements for virtual and medical tickets, with priority levels indicated for medical tickets. The relationships show the flow of tickets between patients, queues, and emergency departments, highlighting the interaction between healthcare professionals and the system.

## Component Diagram
![Component Diagram](https://github.com/user-attachments/assets/d8c16afd-ef69-4240-a7af-6a6297eb2c7b)
The Virtual Triage subsystem encompasses various components as shown in the diagram. These components interact with each other in a sequence like manner, where one cannot exist without one or more of the previous component.

## Deployment Diagram
![Deployment Diagram](https://github.com/user-attachments/assets/998aa41c-49b7-4473-9c57-dbf5781085bf)
The deployment of the application will involve two main components, the host machine and the users machine. The users machine will communicate with a host machine for all information stored involving the application. The users machine's main responsibility will be displaying the application interface on the GUI.

## Implementation

## Contributions
It is important to recognize the each group member attended every team meeting during this Milestone. The following outlines the specific contributions made by each team member:
* Ashley: Completed the User Login Sequence Diagram, as well as the Virtual Triage Ticket, Virtual Triage Queue, and Medical Ticket State Machines. Also assisted with the Level 0 Data Flow Diagram, Class Diagram, and reviewing other diagrams. Worked on the back-end code implementation of the login page.
* Isaac: Completed the Nurse Adds Priority to VTTicket, Patient Enters the Virtual Triage, and Patient appointment sequence diagrams, as well as the Collaboration diagram, and the MTQueue state machine diagram. Also assisted with the Level 0 Data Flow Diagram, Class Diagram, and reviewing other diagrams. Worked on the front-end code implementation of the login page.
* Liam: Created the Activity diagram, ERD diagram, and assisted with the level 0 data flow diagram and Class diagram. Reviewed and made changes to many of the other diagrams. Worked with Isaac on the front end of the webpage. Wrote half of the incremental construction wiki page.
* Erich: Completed the Level 0 and Level 1 Data Flow Diagrams, Component Diagram, Deployment Diagram, and the Account State Machine Diagram. Assisted with the Class Diagram and reviewing diagrams. Worked on the back-end code implementation of the login page.

# Architecture Documentation Package

# Architecture Package Review: First Group

### 1. Question Set Name: Capturing Stakeholder Concerns

### 2. Purpose:
The purpose of this question set is to assess how effectively the Mr. ED architecture addresses stakeholders' concerns and interests, as well as to evaluate their overall satisfaction.

### 3. Stakeholders and Concerns:
All stakeholders must have their concerns, roles, and interests represented within the architecture for the Mr. ED application.

### 4a. Questions
#### Respondents: All Stakeholders
1. List all your concerns corresponding to the architecture. Are all these concerns addressed? <br>*Answer: No data protection, no notification for when patient is next in line. Yes, the concerns are addressed.*
2. ​​Is the architecture documentation clear and understandable?<br>*Answer: The architecture documentation is very easy to read and explains the architecture very well. There was a clear understanding of the architecture once finished reading the architecture package.*
3. Are there any inconsistencies between the architecture diagrams, textual descriptions, and models?<br>*Answer: There are a few inconsistencies between the architecture diagrams and current architecture. Specifically, the sequence diagrams and class diagram.*
4. Does the architecture meet all needs of the stakeholders?<br>*Answer: Yes, the architecture meets all the needs of the stakeholders.*
5. Does the architecture protect my data?<br>*Answer: No.*
6. List potential risks that you see arising from our architecture?<br>*Answer: No data protection and patients do not get a warning when they need to be at the hospital soon (being next in line).*

#### Respondents: Medical Personal
1. Does the architecture follow industry standards and guidelines?<br>*Answer: No data protection, which is critical with industry standards and guidelines.*
2. Are there any potential risks with the current implementation that are not addressed?<br>*Answer: Yes, no data protection and no notification when user is next in line (come to hospital now).*
3. How easily can the architecture accommodate future change?<br>*Answer: Very easily.*

#### Respondents: Medical Clientele
1. Is the architecture an improvement to the current method used?<br>*Answer: Yes, the architecture is an improvement to the current method used.*
2. Is the architecture efficient and easy to use?<br>*Answer: Yes.*

### 4b. Expected Answer
For any concerns listed by the stakeholders, they should be properly addressed. The documentation should be clear and understandable. The diagrams, descriptions and models should be consistent. The architecture should meet the needs of the stakeholders. The architecture should protect stakeholder data. The risks from our architecture should be properly addressed. The architecture should follow industry standards and guidelines. The architecture should be future-proof. The architecture should improve upon the currently used method. The architecture should be efficient and easy to use.

### 4c Criticality
Questions concerning baseline architecture function are most important, followed by questions concerning industry standard, followed by questions concerning ease of use.

### 5. Advice
This question set is appropriate for determining the needs of our stakeholders and whether or not they have been met. It ensures that concerns regarding functionality, data protection, and usability are addressed comprehensively. Additionally, it highlights areas for improvement by evaluating alignment with industry standards and accommodating future changes. By systematically documenting stakeholder feedback, this process fosters collaboration and supports informed decision-making to refine the architecture.


# Architecture Package Review: Second Group

### 1. Question Set Name: Capturing Stakeholder Concerns

### 2. Purpose:
The purpose of this question set is to assess how effectively the Mr. ED architecture addresses stakeholders' concerns and interests, as well as to evaluate their overall satisfaction.

### 3. Stakeholders and Concerns:
All stakeholders must have their concerns, roles, and interests represented within the architecture for the Mr. ED application.

### 4a. Questions
#### Respondents: All Stakeholders
1. List all your concerns corresponding to the architecture. Are all these concerns addressed?<br>*Answer: No data protection. This concern is addressed in the architecture package.*
2. ​​Is the architecture documentation clear and understandable?<br>*Answer: Yes, it was very clear.*
3. Are there any inconsistencies between the architecture diagrams, textual descriptions, and models?<br>*Answer: A few within the sequence diagrams.*
4. Does the architecture meet all needs of the stakeholders?<br>*Answer: Although it might not meet all the wants like a map etc. It definitely meets the fundamental needs of all stakeholders.*
5. Does the architecture protect my data?<br>*Answer: No.*
6. List potential risks that you see arising from our architecture?<br>*Answer: No data protection.*

#### Respondents: Medical Personal
1. Does the architecture follow industry standards and guidelines?<br>*Answer: Although the architecture does well at following the industry standards and guidelines, it falls short with data protection. There is no architecture present to secure user data.*
2. Are there any potential risks with the current implementation that are not addressed?<br>*Answer: Yes, there is no data protection and cybersecurity.*
3. How easily can the architecture accommodate future change?<br>*Answer: It can accomodate future easily. For examples, new priorities and emergency departments can be implemented easily.*

#### Respondents: Medical Clientele
1. Is the architecture an improvement to the current method used?<br>*Answer: Yes, because there is no method currently that allows patients to enter emergency triage virtually.*
2. Is the architecture efficient and easy to use?<br>*Answer: Yes, it is very simple.*

### 4b. Expected Answer
For any concerns listed by the stakeholders, they should be properly addressed. The documentation should be clear and understandable. The diagrams, descriptions and models should be consistent. The architecture should meet the needs of the stakeholders. The architecture should protect stakeholder data. The risks from our architecture should be properly addressed. The architecture should follow industry standards and guidelines. The architecture should be future-proof. The architecture should improve upon the currently used method. The architecture should be efficient and easy to use.

### 4c Criticality
Questions concerning baseline architecture function are most important, followed by questions concerning industry standard, followed by questions concerning ease of use.

### 5. Advice
This question set is appropriate for determining the needs of our stakeholders and whether or not they have been met. It ensures that concerns regarding functionality, data protection, and usability are addressed comprehensively. Additionally, it highlights areas for improvement by evaluating alignment with industry standards and accommodating future changes. By systematically documenting stakeholder feedback, this process fosters collaboration and supports informed decision-making to refine the architecture.

# Architecture Package Review: Analysis and Comparison
The following is an analysis and comparison of the architecture package reviews completed by two different groups:
* The architecture documentation was clear, simple, and understandable to read. 
* Both groups were concerned about data protection and security. Currently, this is out of scope for our project.
* Group 1 is concerned that the patient will not be notified when they are next in line to be seen by a doctor at the hospital. However, the patient is notified whenever their spot in line changes. When the patient is 1st in line, that means they are next. Thus, a patient can choose when they believe they should go to the hospital depending on their place in line and distance from their chosen hospital.
* Both groups identified inconsistencies between the architecture diagrams and architecture, including the class diagram (noted by Group 1) and the sequence diagrams (noted by Group 1 and 2). This has since been fixed.
* Both groups recognized that the architecture can accomodate future change easily.


# Design Diagrams Modifications

## Class Diagram

![Screenshot 2024-12-04 at 5 25 52 PM](https://github.com/user-attachments/assets/47d24f7f-1d31-4701-8847-feeb903dd31a)

This class diagram demonstrates the use of multiple design patterns in the system. The Factory Pattern is evident in the createVT() method, abstracting the creation of virtual triage tickets. The State Pattern is represented by transitions in ticket states, such as prioritization in MedicalTicket. The system follows the MVC Pattern, separating data models (User, VT Ticket, MedicalTicket) from logic (e.g., register(), login()) and connecting to the React frontend for rendering. While the Decorator Pattern and Observer Pattern are primarily implemented in the API and frontend, this diagram reflects the extensibility and event-driven nature of the system’s architecture.

## ERD

![Screenshot 2024-12-04 at 3 19 01 PM](https://github.com/user-attachments/assets/46018262-e99f-4c14-8a00-f496566453ec)


This final rendition of the Entity Relationship Diagram was required, as we made several changes to the structure of our data from Milstone 3. Firstly, we eliminated the admin portion of the ERD altogether. Instead of having an admin class, our group members act as administrators, creating and deleting nurse and doctor accounts as needed. Furthermore, "doctor", "nurse" and "patient" were all generalized to "user" which carries the attribute "userType" in order to differentiate patients, doctors and nurses. In addition to these major changes, some attributes were added to all the remaining entities in order to reflect their state in our database. The most critical addition was the "inTriage" boolean, added to "users" which is a state variable that manages whether a user is eligible to submit a triage form or not. Having this distinction between users is essential as it ensures that each patient has no more than 1 instance of a ticket being processed at one time.

# Final Implementation of the Mr. ED System
Specify the remaining implementation goals for this last sprint. Implement them and comment on the completion. Describe what goals were in the previous sprints, why they were shifted, and when they were completed.

The following describes the goals in each sprint/milestone:
* Milestone 1: Obtain a clear idea of the project's system, identify primary actors, create and describe use case diagrams.
* Milestone 2: Develop a comprehensive plan for the code architecture, complete all required design diagrams, complete the full-stack development (front-end, back-end, database, and connections) for the login and registration pages.
* Milestone 3: Complete 80% of the system's code, implement design patterns and architectural tactics, and update design diagrams. 
* Milestone 4: Complete the remaining features, minor bug fixes, and styling for this web application, write and review the architecture package, and update design diagrams. 

Some goals in these milestones were moved to other milestones.
* Milestone 1: All goals were completed in Milestone 1.
* Milestone 2: There were difficulties with creating the connections between the front-end, back-end, and database in MongoDB. This task was shifted to and completed in Milestone 3. All other goals set for Milestone 2 were completed in Milestone 2.
* Milestone 3: All goals were completed in Milestone 3.
* Milestone 4: All goals were completed in Milestone 4. 

A detailed description of the implementation goals for this last sprint are described below. All implementation goals set for Milestone 4 were completed.
* Doctor view: View the medical ticket details (priority, symptoms, emergency department, and medical information) and accept the ticket to treat the patient. 
* Notify patient: Notify the patient on the "Patient Waiting" screen. When the nurse has set a priority to the patient's ticket, the patient will be notified what place in line they are in. If more patients enter the queue, the place in line will continue to be updated. In addition, the patient will be notified when the doctor is ready to see them. 
* User authentication: Only allow certain user types to view/use certain pages. For example, Patients should only be allowed to access the "Enter Virtual Triage" page. 
* Added multiple rest API routes, with GET and POST HTTP methods used. 

The Mr. ED web application is now complete and fully functional.

** It is very important to note that this web application will not function without our MongoDB database. If needed, we can come to campus and demo it. **

# Contribution Summary
* Ashley: Worked on the doctor view feature so the doctor can select and view medical ticket details. Performed testing on the web application. Completed documentation in the Wiki, including the Incremental Construction and a description of our final implementation. Conducted the review of the architectural package.
* Liam: Implemented the front and back end code necessary for the nurse point of view (viewing all triages, opening one, assigning it a priority and creating a medical ticket out of it). Also implemented all of the emergency department code (front and back end as well), allowing Mr ED to display the wait time of each emergency department based on the number of active medical tickets that reference it. Updated the ERD and Class diagram and wrote descriptions of both.
* Erich:
* Issac:
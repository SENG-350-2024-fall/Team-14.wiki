# Architecture Documentation Package

# Architecture Package Review

# Design Diagrams Modifications

# Final Implementation of the Mr. ED System
Specify the remaining implementation goals for this last sprint. Implement them and comment on the completion. Describe what goals were in the previous sprints, why they were shifted, and when they were completed.

The following describes the goals in each sprint/milestone:
* Milestone 1: Obtain a clear idea of the project's system, identify primary actors, create and describe use case diagrams.
* Milestone 2: Develop a comprehensive plan for the code architecture, complete all required design diagrams, complete the full-stack development (front-end, back-end, database, and connections) for the login and registration pages.
* Milestone 3: Complete 80% of the system's code, implement design patterns and architectural tactics, and update design diagrams. 
* Milestone 4: Complete the remaining features for this web application, minor bug fixes, and styling.

Some goals in these milestones were moved to other milestones.
* Milestone 1: All goals were completed in Milestone 1.
* Milestone 2: There were difficulties with creating the connections between the front-end, back-end, and database in MongoDB. This task was shifted to Milestone 3.




At the end of Milestone 4. we have completed the Mr. ED web application. The remaining features (doctor view, notify patient, user authentication, and rest API routes), minor bug fixes, and styling were implemented in the web application. 

The following describes each feature that was implemented in this milestone:
* Doctor view: View the medical ticket details (priority, symptoms, emergency department, and medical information) and accept the ticket to treat the patient. 
* Notify patient: Notify the patient on the "Patient Waiting" screen. When the nurse has set a priority to the patient's ticket, the patient will be notified what place in line they are in. If more patients enter the queue, the place in line will continue to be updated. In addition, the patient will be notified when the doctor is ready to see them. 
* User authentication: Only allow certain user types to view/use certain pages. For example, Patients should only be allowed to access the "Enter Virtual Triage" page. 
* Added multiple rest API routes, with GET and POST HTTP methods used. 

With the features implemented in Milestone 3 and Milestone 4, we have a complete and fully functional web application for Mr. ED.

** It is very important to note that this web application will not function without our MongoDB database. If needed, we can come to campus and demo it. **

Our goals for Milestone 4 was to complete the remaining features for this web application, fix minor bugs, and implement styling. The goals for Milestone 4 were:
* View for doctors only: View the medical ticket details (priority, symptoms, emergency department, and medical information). The doctor will be able to accept the ticket to tend to the patient in this view.
* Notify patient: Notify the patient what place they are in line in the waiting room, and notify the patient when the doctor is ready to see them.
* User authentication: Only allow certain user types to view/use certain pages. For example, Patients should only be allowed to access the "Enter Virtual Triage" page. 



doctor ticket viewing and submitting, patient notifications, user authentication, added multiple rest API routes

Specify the remaining implementation goals for this last sprint. Implement them and comment on the completion. Describe what goals were in the previous sprints, why they were shifted, and when they were completed.
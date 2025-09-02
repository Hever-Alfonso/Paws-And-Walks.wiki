## 1. Architecture & Data  

### 1.1 Deployment Diagram  
The following diagram illustrates the integration of the different system components, including the web application, the database, and the client devices.  

**Technologies used:**  
- **Frontend:** HTML, CSS, Bootstrap, JavaScript  
- **Backend:** Django (Python 3.13)  
- **Database:** PostgreSQL  
- **Hosting:** Heroku (development: localhost)  
- **Version Control:** GitHub  

👉 *Deployment Diagram will be added here*  

---

### 1.2 Component Diagram  
This diagram represents the main software modules and their dependencies.  

**Main modules:**  
- **Authentication Module** – manages login, logout, and registration (restricted to `@eafit.edu.co`).  
- **User Management** – stores and updates profiles of owners and sitters.  
- **Service Management** – creates, edits, and deletes service requests.  
- **Search & Matching** – filters available sitters based on price and availability.  
- **Reviews & Feedback** – allows owners to leave comments about sitters.  

👉 *Component Diagram will be added here*  

---

### 1.3 Data Model  
The Relational Database Schema (RDS) defines the logical structure of the system.  

**Main entities:**  
- **User** (`id`, `name`, `email`, `password`, `role`)  
- **Pet** (`id`, `name`, `type`, `owner_id`)  
- **ServiceRequest** (`id`, `service_type`, `description`, `price`, `status`, `owner_id`)  
- **SitterProfile** (`id`, `bio`, `photo`, `price_range`, `availability`, `user_id`)  
- **Review** (`id`, `rating`, `comment`, `owner_id`, `sitter_id`)  

👉 *Entity–Relationship Diagram will be added here*  

---

## 2. Mockups  

Mockups illustrate the main views of the platform.  

**Screens included:**  
1. **Home Page** – general navigation.  
2. **Login & Register** – validation of university email.  
3. **Service Request Form** – owners request dog walking/sitting services.  
4. **Sitters List** – available sitters with photo, bio, and price.  
5. **Profile Page** – sitter profile with reviews.  

👉 *Screenshots or wireframes will be added here*  

---

## 3. Repository  

🔗 [Paws & Walks GitHub Repository](https://github.com/Hever-Alfonso/Paws-And-Walks)  

**Commit conventions:**  
- Each team member must contribute with commits.  
- Messages must be clear and descriptive.  
- Examples:  
  - `git commit -m "Added sitter model and initial migration"`  
  - `git commit -m "Implemented service request creation form"`  

---

## 4. Video  

A short video (5–8 minutes) will present the team’s progress.  

**Video structure:**  
1. **Team and problem situation** (~1 min)  
2. **Solution design** (~2 min)  
3. **User stories committed for the Sprint** (~1 min)  
4. **Implementation demo** (~3 min)  
5. **Closing & Next steps** (~1 min)  

👉 *YouTube link will be added here*  

---

## 5. Project Management

📅 **Meeting date:** September 1, 2025  

The team held an internal meeting to discuss the division of responsibilities for Deliverable 2 and to decide on the specific focus of each member.  
- Moises worked on Section 1.1 (Deployment Diagram).  
- Sebastián worked on Section 1.2 (Component Diagram).  
- Sofía Vélez worked on Section 1.3 (Data Model).  
- Laura worked on Section 2 (Mockups).  
- Hever worked on Section 3 (Repository).  
- All members collaborated on Sections 4 (Video) and 5 (Project Management).  

This meeting helped us align on priorities, clarify responsibilities, and plan the workload for the sprint.

<img width="2880" height="1800" alt="image" src="https://github.com/user-attachments/assets/ef5771e7-7380-4910-ba64-da7f98e6d6c1" />
  

### Weekly Meetings  

**Hever Andre Alfonso Jiménez**  
- **Last week:** Participated in the meeting with the professor to review improvements and clarify how to start the development of the project. Started coding the repository and prepared Section 3 (Repository), including the initial `README.md` and `requirements.txt`.  
- **This week:** Focused on coding to achieve the first MVP version of the platform. Completed Section 3 by finalizing repository documentation and testing the installation process.  
- **Problems:** Uncertainty about which libraries to include in `requirements.txt` and the need to improve commit frequency among team members.  

**Moises Arturo Vergara Garcés**  
- **Last week:** Worked on Section 1.1 (Deployment Diagram), designing how the system would integrate servers, clients, and the database. Also joined the professor’s meeting to align on expectations.  
- **This week:** Finalized the Deployment Diagram for Deliverable 2 and refined the explanation of the technologies used. Supported team members in aligning their diagrams.  
- **Problems:** Some difficulties in choosing the right UML notation and tools to build the diagram. Needed extra coordination to make the diagram consistent with the other sections.  

**Sebastián Rodríguez Bayona**  
- **Last week:** Drafted Section 1.2 (Component Diagram), analyzing modules and dependencies. Compared it with the user stories to make sure functionality was represented.  
- **This week:** Completed the Component Diagram with descriptions of each module. Also reviewed consistency between Sections 1.1, 1.2, and 1.3.  
- **Problems:** At first, was unsure about the level of detail required in the diagram. Faced alignment challenges to ensure the diagram matched both the architecture and MVP.  

**Sofía Vélez**  
- **Last week:** Worked on Section 1.3 (Data Model), drafting the first version of the database schema. Helped in the creation of relationships between entities based on the backlog.  
- **This week:** Completed the Relational Database Schema and verified that entities were consistent with the requirements. Supported Laura in connecting the mockups to the data flow.  
- **Problems:** Encountered challenges when deciding which attributes to include in each entity and how to avoid redundancy.  

**Laura Sofía Aceros**  
- **Last week:** Worked on Section 2 (Mockups) alongside Sofía Vélez, focusing on the design of main screens like login, service requests, and sitter profiles. Participated in editing and organizing tasks for the deliverable.  
- **This week:** Finalized the mockups with complete wireframes for the MVP prototype. Supported the integration of mockups with the database and repository documentation.  
- **Problems:** Faced difficulties using some of the wireframing tools and in keeping track of feedback through the group chat.  

---

### Sprint Retrospective  

- **Continue doing:** Keep updating the repository with commits, writing documentation, and holding weekly meetings.  
- **Start doing:** Assign responsibilities earlier and focus on delivering an MVP in each sprint. Improve communication by using shared documents instead of only group chats.  
- **Stop doing:** Avoid last-minute task division and stop relying only on general chats, since they cause confusion and loss of important details.  

---

### Assignments  
Each class assignment was developed according to responsibilities and uploaded to the wiki as part of Deliverable 2.  

---

### Requirements  
Requirements were updated for this sprint, with clear statuses, priorities, and responsible members documented.  

---

✅ This page is part of **Deliverable 2** of the course *ST0251 – Software Engineering Project Integrator I* at **Universidad EAFIT**.
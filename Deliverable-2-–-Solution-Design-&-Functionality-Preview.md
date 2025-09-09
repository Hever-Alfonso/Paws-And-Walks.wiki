## 1. Architecture & Data  

### 1.1 Deployment Diagram  
The Deployment Diagram illustrates the integration of the system’s core components: the Django web application, the relational database, and the client devices.  

**Technologies used:**  
- **Frontend:** HTML, CSS, Bootstrap 5, JavaScript  
- **Backend:** Django (Python 3.13)  
- **Database:** SQLite (development), PostgreSQL (production)  
- **Hosting:** Localhost (development), planned deployment on Heroku  
- **Version Control:** GitHub (team collaboration, commit conventions)  

<img width="1236" height="947" alt="image" src="https://github.com/user-attachments/assets/40310905-000f-4d45-9fc6-99c711f8b722" />  

---

### 1.2 Component Diagram  
This diagram represents the main software modules and their dependencies.  

**Main modules:**  
- **Authentication & Registration** – manages login, logout, and signup, enforcing institutional email (`@eafit.edu.co`) and password policy.  
- **User Management** – stores and updates profiles of sitters and owners (bio, photo, contact info).  
- **Service Management** – sitters configure the services they offer (type, price in COP) and owners request services. Supports add, update, and delete.  
- **Search & Matching** – lists available sitters with filtering by service and price.  
- **Reviews & Ratings** – owners leave feedback on sitters, with restriction preventing sitters from reviewing themselves.  

<img width="813" height="567" alt="image" src="https://github.com/user-attachments/assets/abea837c-34c2-4f49-b122-84938fd7e078" /> 

---

### 1.3 Data Model  
The Relational Database Schema (RDS) defines the logical structure of the system. Organizes vital information about owners, caregivers, pets and services within the platform.

**Main entities:**  
- **User** 
- **Pet** 
- **SitterProfile** 
- **ServiceRequest** 
- **ServicePricing** 
- **TimeBlock**  
- **Rating** 


<img width="1000" height="900" alt="Data Model" src="https://github.com/user-attachments/assets/07b18451-dc40-4894-8eac-cd470c7d9ede" />




---

## 2. Mockups  

Mockups illustrate the main views of the platform.  **Each illustration will have its description placed at the bottom.**

**Screens included:**  
1. **Home Page** – general navigation.  
2. **Login & Register** – validation of institutional email (`@eafit.edu.co`).  
3. **Service Request Form** – owners request dog walking/sitting services.  
4. **Sitters List** – available sitters with photo, bio, and price.  
5. **Profile Page** – sitter profile with reviews and ratings.  
6. **Manage Services (NEW)** – sitters configure the services they offer (add, update price in COP, delete).  



<img width="1144" height="854" alt="image" src="https://github.com/user-attachments/assets/c4ee97cb-832b-49b4-bd05-d6c358bcf30c" />
<img width="720" height="841" alt="image" src="https://github.com/user-attachments/assets/dbf7b178-5cbd-4d95-8670-659edf956ee2" />
<img width="654" height="815" alt="image" src="https://github.com/user-attachments/assets/cf2c4ad3-d1ac-4a6c-a160-d05495e39776" />
<img width="782" height="930" alt="image" src="https://github.com/user-attachments/assets/5efa4bec-86a1-4689-96f6-74e9921f8b25" />

 [Click here to have a better view of the mockup](https://miro.com/welcomeonboard/TVJmSTBPL2FCSm1EU0kvRm5OK1lGdG51Mm95K2o5bnJ4RnB4Sm5SVUJ1VStYOU9BbndVcE1ocm42SXN4ck9hR1pTdUJpNjgyUTVEZXJ6UHlRTGVuVndFdjlpODZsNjk1S0dydjhwZEppRzhxSjZGbUhQdDlxakowemJUaWt0ekZhWWluRVAxeXRuUUgwWDl3Mk1qRGVRPT0hdjE=?share_link_id=17399367271)

---

## 3. Repository  

🔗 [Paws & Walks GitHub Repository](https://github.com/Hever-Alfonso/Paws-And-Walks)  

**Commit conventions:**  
<img width="1437" height="778" alt="image" src="https://github.com/user-attachments/assets/7802b2ee-6efc-4263-9e74-9b7456c5bff5" />
In this case, the people responsible for making commits to the repository were Hever Alfonso and Sofía Vélez, since we were in charge of carrying out the initial implementations of the project (MVP) to meet the delivery objective. The work of the other team members is reflected in the different sections of the wiki.  

---

## 4. Video  

A short video (5–8 minutes) will present the team’s progress.  

**Video structure:**  
1. **Team and problem situation** (~1 min)  Sofía
2. **Solution design** (~2 min)  Moises y Sebastián
3. **User stories committed for the Sprint** (~1 min)  Hever
4. **Implementation demo** (~3 min)  Hever
5. **Closing & Next steps** (~1 min)  Laura

📹 [Paws&Walks Video](https://drive.google.com/file/d/1bIf_ZHOl7QvYbjaHy1E7SFjcNVpll7mZ/view?usp=drive_link) 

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
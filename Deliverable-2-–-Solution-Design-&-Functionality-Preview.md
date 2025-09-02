# Deliverable 2 – Solution Design & Functionality Preview  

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

- **Weekly Meetings:** Each member reports progress and obstacles.  
- **Sprint Retrospective:**  
  - *Continue doing* → Commit discipline & documentation.  
  - *Start doing* → Task coordination before coding.  
  - *Stop doing* → Last-minute untested code pushes.  
- **Assignments:** Updated in the Wiki.  
- **Requirements:** Status updated by sprint, with responsible members.  

---

✅ This page is part of **Deliverable 2** of the course *ST0251 – Software Engineering Project Integrator I* at **Universidad EAFIT**.
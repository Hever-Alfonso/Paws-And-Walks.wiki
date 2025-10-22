## 1. Architecture & Data

### 1.1 Deployment Diagram
The Deployment Diagram illustrates how the system’s main components interact within the Paws & Walks architecture.
It shows the integration between the Django web application, its internal apps, the database, static/media servers, and external APIs used to enhance functionality.

**Technologies used:**

* Frontend: HTML, CSS, Bootstrap 5, JavaScript
* Backend: Django Framework (Python 3.13), Gunicorn/uWSGI as WSGI server
* Database: SQLite (development) and PostgreSQL (production)
* AI Integration: OpenAI API (GPT-4 / GPT-3.5 models via aiassistant module)
* Hosting: Localhost for development, planned deployment on Heroku
* Static & Media Files: Served through Django’s file server (/static, /media)
* Version Control: GitHub (team collaboration and commit conventions)


**Diagram:**  
<img width="900" height="753" alt="deployment diagram v2" src="https://github.com/user-attachments/assets/00c100b6-a223-42d1-b560-779e171fc567" />

**Changes made:**  
- Ai assistant integration with OpenAI

---

### 1.2 Component Diagram
This diagram illustrates the main modules of the Pet Care Platform and their dependencies. The core components being: Authentication & Registration, User Management, Service Management, Search & Matching, and Reviews & Ratings and how they interact to deliver the platform’s complete functionality. Additionally, the system connects with external services such as email, data storage, and APIs.

**Diagram:**  
<img width="900" height="600" alt="component diagram v2" src="https://github.com/user-attachments/assets/c3bf312f-bd96-4b04-bc08-9803faf9dd23" /> 

**Module Descriptions:**  

* Authentication & Registration – Login and signup management
* User Management – User profiles and data
* Service Management – Service setup and requests
* Search & Matching – Find and filter sitters
* Reviews & Ratings – Feedback and reputation
* AI Assistant & Chatbot – Conversational user support
* Email Service (External) – Email notifications and verification
* Database / Data Storage (External) – Persistent data storage
* OpenAI API / GPT Integration (External) – AI-powered responses 

**Changes made:**  
* AI Assistant & Chatbot: conversational support and user interaction.
* New external integration: OpenAI API / GPT Integration – powers the chatbot.
---

### 1.3 Data Model
The model defines the logical structure of platform, organizing essential data about users, pets, sitters, services, and interactions. It connects entities to support service requests, scheduling, pricing, reviews, and communication between users.

**Main entities:**

* User – stores user credentials and profile info.
* Pet – contains pet details and ownership.
* SitterProfile – sitter information and ratings.
* ServiceRequest – links owners, sitters, and pets for service bookings.
* ServicePricing – defines service types and costs.
* TimeBlock – sitter availability schedule.
* Rating – feedback and review data.
* ChatConversation – records communication sessions.
* ChatMessage – individual chat messages.

**Diagram:**  
<img width="700" height="1000" alt="data model v2" src="https://github.com/user-attachments/assets/d6404248-bf84-4fdd-a3df-143520ca4c64" />

**Changes made:**  
* Added ChatConversation and ChatMessage entities to support messaging between users and the AI assistant.
* Extended relationships among User, SitterProfile, and Rating for better tracking of feedback and service interactions.

---

## **2. Corporate Image**

### **Brand Identity**

**Paws & Walks** represents trust, companionship, and care — values that reflect our mission to connect pet owners with reliable walkers and caregivers through a secure, friendly, and transparent platform.  
Our brand identity evokes empathy, warmth, and professionalism while maintaining a clean, modern look suitable for our digital environment.

---

### **Logo**
![Logo_PW](https://github.com/user-attachments/assets/8f1253c7-d494-4aa6-ad70-472c87c2e687)

Our logo combines the figures of a **dog and a cat** in a minimalist, continuous line that symbolizes connection and harmony between pets and humans.  
Its simple geometry and balanced proportions make it easily adaptable across digital and printed materials (website, social media, documentation, etc.).

**Logo Type:** Combination mark (isotype + logotype)

**Usage Guidelines:**
- Use the logo on light backgrounds.  
- Do not stretch, recolor, or apply effects.  
- Use the monochrome version for dark backgrounds.

---

### **Slogan**

> **“Connecting Paws with Trust.”**

This slogan summarizes our brand purpose — building a reliable bridge between pet owners and caregivers through technology and community trust.

---

### **Color Palette**

Our color palette conveys friendliness, reliability, and calmness — key traits of a pet care service.

| **Color** | **HEX Code** | **Meaning / Usage** |
|------------|---------------|--------------------|
| **Soft Beige** | `#F6F1E7` | Background tone symbolizing warmth and simplicity. |
| **Charcoal Black** | `#2E2E2E` | Main text and typography for strong contrast and readability. |
| **Warm Brown** | `#A47551` | Accent color representing natural connection and trust. |
| **White** | `#FFFFFF` | Secondary color for highlights and buttons, symbolizing calm and care. |

---

### **Typography**

Our typography system ensures readability and brand consistency.

- **Headings:** *Poppins* — friendly and approachable.  
- **Body Text:** *Open sans* — clean and modern, ideal for long text and UI components.

---

### **Integration**

The **Paws & Walks** identity is consistently applied

![PW](https://github.com/user-attachments/assets/b033f673-dc4b-4c9c-9bcf-c9e1fe9661f2)

![PW2](https://github.com/user-attachments/assets/86320d8e-0678-4901-b8c2-c71839e6acd7)

![PW3](https://github.com/user-attachments/assets/517e03e7-65ac-4cba-a99f-dd86a0920188)

![PW4](https://github.com/user-attachments/assets/45f4b6c9-5952-4a9a-8515-b82c58faeb70)

- The **logo** is visible.  
- The **color palette** defines the interface elements.
- **Typography** ensures a cohesive experience.

---

## 3. Repository

Confirm that the repository meets all technical documentation and dependency requirements.

- Each team member has made commits with clear, descriptive messages.  
- `requirements.txt` includes all libraries needed to run the project.  
- `README.md` contains detailed setup and execution instructions.  

**Repository link:** [https://github.com/Hever-Alfonso/Paws-And-Walks](https://github.com/Hever-Alfonso/Paws-And-Walks)

---

## 4. Usability and Acceptance Testing Plan

### 4.1 Objective

The main objective of this test was to verify that *Paws & Walks* provides an intuitive, reliable, and engaging experience for users seeking or offering pet care services.
The test aimed to ensure that any user, regardless of technical expertise, could easily:

* Create an account and log in without technical difficulties.
* Register their pet’s information (name, type, breed, age, and weight).
* Post a service request such as “Need a dog walker on Mondays.”
* Browse caregiver profiles, review their pricing, availability, and ratings.
* Communicate through the integrated chat system, schedule appointments, and leave post-service feedback.
* Interact with the AI assistant to ask questions about pet care and receive clear, empathetic, and informative responses.

Ultimately, the test sought to validate the overall usability, functional stability, and user satisfaction of the MVP before broader deployment.

---

### 4.2 User Context
**Target User Profile**

The main users of Paws & Walks are pet owners and caregivers (walkers or sitters) between 20 and 45 years old, with moderate experience using digital platforms and regular access to the internet through smartphones or computers.
They are typically students or professionals living in urban areas, looking for trustworthy, easy-to-use, and friendly ways to manage pet care services.

**Usage Scenario**

Sebastián needs someone to walk his dog, Max, while he’s away for the weekend. He logs into Paws & Walks, registers his pet, and posts a service request.
Laura, a caregiver, reviews the request, accepts it, and communicates with Sebastián through the integrated chat. After the service, Sebastián leaves a rating and comment on her profile.

This scenario allows testing of the MVP’s core functions: user registration, posting requests, chat interaction, scheduling, and submitting reviews.

**Environment**

Testing was performed in a controlled environment using laptops and smartphones with stable internet access.
Participants alternated between pet owner and caregiver roles to evaluate usability from both perspectives.


---

### 4.3 Assigned Tasks

Participants were asked to perform specific actions to assess the clarity, consistency, and overall usability of each process.

**Task List**

1. **Register and log in**

   * Success criteria: The user successfully accesses the main dashboard.

2. **Register a pet profile**

   * Success criteria: Pet data is saved and displayed correctly.

3. **Create a new service request**

   * Success criteria: The request appears under the “Requests” section.

4. **View a caregiver’s profile and check their rates**

   * Success criteria: Information is clear and prices are easily understood.

5. **Send a message through the chat**

   * Success criteria: Message is delivered and displayed correctly.

6. **Schedule an appointment**

   * Success criteria: Both parties see the confirmed date and time.

7. **Submit a post-service review**

   * Success criteria: The rating and comment appear on the caregiver’s profile.

8. **Ask the AI assistant a common pet-care question**

   * Success criteria: The response is accurate, helpful, and empathetic.

Each task was tracked for completion time, number of errors, and subjective ease of use.

---

### 4.4 Test Method

As *Paws & Walks* has not yet been deployed publicly, usability testing was conducted **internally by the development team**.
The goal was to evaluate the platform’s core functionalities, visual flow, and overall ease of use before release.

Testing sessions were performed in a **controlled environment**, where team members acted as both pet owners and caregivers to simulate real interaction scenarios.

* **Observation notes:**
  Each team member recorded detailed notes during their session, documenting navigation behaviors, interface reactions, and any usability issues or confusion encountered. These observations allowed the group to identify friction points and design inconsistencies.

* **Screenshots and visual documentation:**
  Screenshots were captured throughout the process to illustrate task execution, interface layout, and areas that required improvement. This visual record served as the main form of qualitative evidence for the evaluation.

* **Collaborative review:**
  After testing, the team discussed their findings collectively, comparing user paths and summarizing recurring issues or strengths.

For this first testing phase, **no external participants or automated tools** were used. However, the team plans to include **external users, structured surveys, and data-tracking tools** in later stages once the platform is deployed to a public environment.

---

### 4.5 Pre-Test Questions

Before beginning the session, participants were asked:

1. How often do you seek help for pet-care services?
2. What do you consider most important when choosing a caregiver? (price, reviews, availability, experience)
3. Have you ever used a digital platform for pet sitting or dog walking before?
4. On a scale of 1 to 5, how comfortable are you with using mobile apps for everyday tasks?

These questions established the participants’ prior experience and expectations.

---

### 4.6 Post-Test Questions

After completing all tasks, participants reflected on their experience:

1. How easy was it to perform the required tasks? (1 = very difficult, 5 = very easy)
2. Was there any feature or section that felt confusing or unclear?
3. Would you feel confident using this system for a real booking?
4. Would you recommend *Paws & Walks* to other pet owners?
5. What would you improve or change to enhance the experience?

Responses were collected informally and discussed collaboratively to identify immediate improvements.

---


### **4.7 Results and Analysis**

The usability test was conducted **internally by the project team members**, since *Paws & Walks* has not yet been deployed to external users.
Each member participated in both roles (as a **pet owner** and as a **caregiver**) to simulate realistic interactions and evaluate the platform’s overall usability from different perspectives.

**Strengths Identified**

* The **AI assistant** was one of the most valued features: team members found its answers accurate, clear, and context-aware regarding pet information.
* The **service-request workflow** proved intuitive and quick to complete.
* **Caregiver profiles** displayed information clearly, especially pricing and ratings.
* The **registration process** worked smoothly with no functional errors.

**Areas for Improvement**

* The *“Schedule Appointment”* button needs greater visibility on smaller screens.
* The *“Leave a Review”* option was not immediately intuitive to find after completing a service.
* The chat currently lacks **image-sending capability**, which several members attempted to use naturally.
* The team also suggested adding **read receipts** to confirm that messages have been viewed.

**Notable Team Feedback**

> “The assistant gave helpful and friendly advice about pet care.”
> “Posting a request felt fast and straightforward.”
> “It would improve the experience if we could send pet pictures through the chat.”

**Summary**

* **Tested by:** internal development team only
* **Task completion rate:** 100 % (all members completed the assigned tasks)
* **Average completion time:** under 2 minutes per action
* **Reported issues:** minor UI-visibility problems; no backend or logic errors detected

These internal tests confirmed that the system is stable, responsive, and ready for external user testing once deployed.

The feedback gathered from team observations will guide the next iteration, focusing on improving the chat interface and enhancing task visibility.


---

### 4.8 Comments and Conclusions

The usability and acceptance testing confirmed that *Paws & Walks* effectively fulfills its purpose — creating a simple, trustworthy, and enjoyable environment for connecting pet owners and caregivers.

Participants consistently highlighted the system’s clarity, speed, and friendliness.
The integration of the AI assistant added significant value, offering intelligent and empathetic guidance during interactions.

Based on the collected feedback, the following enhancements are being implemented for the next release:

* **UI adjustments:** repositioning and enlarging the *Schedule* and *Review* buttons
* **Chat improvements:** adding message read receipts and the ability to send pet images
* **AI enhancement:** expanding the assistant’s ability to interpret photo-based queries (e.g., “Does my pet’s food look safe?”)

In conclusion, *Paws & Walks* demonstrated strong technical stability, high user satisfaction, and clear scalability potential.
The MVP has been validated as a **functional and user-friendly platform**, ready for public deployment with minor iterative refinements.



---

## 5. Project Management

### 5.1 Backlog
During this sprint, the project backlog was updated to include new functionalities related to the integration of the **AI chat assistant** and improvements in the user experience.  
The following changes and additions were made:

1. **New User Stories Added**
   - **User Story #11:** Register Pet Information for AI Chat – allows users to input their pet’s details (name, age, breed, type, and weight) before starting the AI chat.  
   - **User Story #7:** Start AI Chat Session with Pet Context – ensures the chat uses the stored pet data to provide personalized responses.  
   - **User Story #8:** Analyze Pet Weight and Give Feedback – enables the AI to evaluate if the pet’s weight is ideal according to its breed and age.  
   - **User Story #9:** General Pet Care Question Handling – allows the AI to respond to open-ended questions about pet care, nutrition, and behavior.


2. **Priority and Responsibility Updates**
   - Each new AI-related story was assigned to a specific team member based on their role:
     - **Sebastián Rodríguez Bayona:** Frontend integration for pet data form.  
     - **Hever Alfonso:** AI backend connection and API management.  
     - **Sofía Vélez:** Data model and AI logic for health evaluation.  
     - **Moisés Vergara:** Chat enhancement and natural language handling.  
   - Priorities were defined using the **MoSCoW method**, emphasizing AI chat setup as **Must Have** for the MVP.

3. **General Improvements**
   - Added descriptions and acceptance criteria for all user stories.  
   - Updated the GitHub Project Board to reflect the current progress.  
   - Improved task clarity and alignment between frontend, backend, and AI modules.

These updates ensure that the backlog accurately represents the current project scope and supports the MVP’s objective: delivering a functional and intelligent platform that connects pet owners with caregivers through an AI-enhanced experience. 
*https://github.com/users/Hever-Alfonso/projects/2/views/1*

### 5.2 Weekly Meetings

# Project Management

## Meeting date: October 21, 2025

The team held an internal meeting to define priorities for **Deliverable 3 (MVP)**, focusing on the integration of **AI features**, usability improvements, and documentation updates. Each member was assigned responsibilities aligned with their previous work while incorporating new sprint goals.

- **Moises Arturo Vergara Garcés** worked on **Section 1.1 (Deployment Diagram)**, updating the architecture to include the AI module and API communication layer.
- **Sebastián Rodríguez Bayona** worked on **Section 1.2 (Component Diagram)**, integrating the new AI components and clarifying interactions between backend services.
- **Sofía Vélez** worked on **Section 1.3 (Data Model)**, expanding the relational schema to support user activity tracking and AI feedback storage.
- **Laura Sofía Aceros** worked on **Section 2 (Corporate Image & UI Design)**, refining mockups and ensuring that branding elements were consistent across AI-assisted interfaces.
- **Hever Andre Alfonso Jiménez** worked on **Section 3 (Repository)**, implementing backend logic for the MVP, documenting the installation process, and integrating the AI functionality into the core project.
- **All members** collaborated on **Sections 4 (Usability & Acceptance Testing)** and **5 (Project Management)** to evaluate user interactions with the AI-enhanced features and plan the sprint delivery.

This meeting helped the team align goals, clarify responsibilities, and ensure a smooth delivery of the MVP with the new AI component fully integrated.
 

*<img width="391" height="833" alt="image" src="https://github.com/user-attachments/assets/f264953a-c2ee-4f17-9fa7-3176ef6ac3ea" />*

## Weekly Meetings

### Hever Andre Alfonso Jiménez
- **Last week:** Led the repository integration of the AI-based feature, connecting the backend to the trained model for intelligent recommendations. Reviewed pull requests and updated documentation for the MVP setup.
- **This week:** Focused on debugging the AI endpoints, validating model responses, and ensuring seamless user experience during testing. Coordinated the final deployment of the MVP.
- **Problems:** Some latency issues in AI inference during local testing. Needed to optimize model loading and response time.

---

### Moises Arturo Vergara Garcés
- **Last week:** Revised the **Deployment Diagram** to include the AI service node and ensure consistency with the new architecture. Collaborated with Hever on defining the backend-to-AI communication flow.
- **This week:** Finalized the deployment details and environment configurations (Docker and environment variables) for stable AI interaction.
- **Problems:** Faced version conflicts between dependencies used by the AI service and the main API.

---

### Sebastián Rodríguez Bayona
- **Last week:** Updated the **Component Diagram** to reflect modular communication between the AI component and other backend modules. Defined clearer data flow among components.
- **This week:** Documented each component’s responsibility, focusing on scalability and reusability for future features.
- **Problems:** Encountered ambiguity in how to represent the AI connector component in UML notation, which required further alignment with the professor’s guidelines.

---

### Sofía Vélez
- **Last week:** Extended the **Relational Database Schema** to store AI feedback data, logs, and user interaction results. Supported Hever by preparing datasets used for model validation.
- **This week:** Validated relational integrity across new AI-related tables and updated ER diagrams accordingly.
- **Problems:** Faced challenges in linking AI-related data without introducing redundancy or overfitting risks.

---

### Laura Sofía Aceros
- **Last week:** Improved the **mockups** to showcase AI interaction points (suggestions, chat prompts, or recommendations). Updated UI components to align with the brand identity.
- **This week:** Conducted usability testing sessions focusing on AI interaction clarity and user comprehension.
- **Problems:** Users found some AI prompts unclear; adjustments to copywriting and interface flow were needed.

---

## Sprint Retrospective

- **Continue doing:**  
  Keep maintaining clear documentation and frequent commits. Continue integrating AI capabilities in small, testable increments and validate user experience improvements through feedback.

- **Start doing:**  
  Automate AI testing through mock datasets and unit tests. Start performing continuous integration checks to ensure model stability during deployment.

- **Stop doing:**  
  Avoid last-minute merges without review. Prevent isolated work on AI features; ensure all integrations are reviewed collectively to maintain consistency.

---

## Assignments
Each team member completed their assigned sections from the backlog for Deliverable 3. Tasks were expanded to include AI-related updates, ensuring that the MVP integrates intelligent responses and data-driven interactions.

---

## Requirements
All user stories were reviewed and updated according to Deliverable 3 objectives.  
Statuses were adjusted to reflect:
- Completed: Core MVP functionality and AI integration.  
- In progress: Usability refinements and performance tuning.  
- Pending: Optional advanced AI features to be developed in future iterations.

All updates were synchronized with the GitHub Project board and validated with the Product Owner during review.


### 5.3 Retrospective
After completing the Sprint Review for **Deliverable 3 (MVP)**, the team conducted a retrospective session to reflect on the progress achieved, identify improvement opportunities, and discuss lessons learned during the integration of the AI module and the refinement of the platform.

#### Continue Doing
- Keep maintaining constant communication through weekly meetings and progress reports.  
- Continue documenting commits clearly and using meaningful messages to ensure traceability.  
- Maintain collaborative testing and peer reviews, especially when implementing new features or updating shared modules.  
- Keep improving the AI integration pipeline to ensure the system provides relevant and consistent results.  

#### Start Doing
- Begin automating test cases for both AI features and core modules to reduce manual validation effort.  
- Start integrating user analytics tools to measure how users interact with the AI features and improve model accuracy over time.  
- Enhance cross-functional reviews (design–backend–AI) to ensure alignment and reduce inconsistencies in future iterations.  
- Plan shorter development cycles to test and iterate faster on AI-driven features.  

#### Stop Doing
- Stop postponing documentation updates until the end of the sprint; instead, document changes as they happen.  
- Avoid last-minute merges or unreviewed pull requests to minimize deployment conflicts.  
- Eliminate isolated work on AI logic; ensure all implementations are shared and reviewed collaboratively.  
- Reduce over-dependence on synchronous meetings — rely more on asynchronous updates through GitHub and shared dashboards.  

---

**Summary:**  
This retrospective allowed the team to identify clear priorities for continuous improvement. The integration of the AI module represented a major milestone for the MVP, and the team agreed to focus future efforts on automation, analytics, and consistent documentation to improve performance and maintainability across all project components.  

---

## 6. Sprint Review

Summarize the Sprint Review activities:

1. **Team Pitch** – delivered by one team member.  
2. **Demo of Functionality** – show key features developed in this sprint.  
3. **Highlight** the highest-value requirements implemented for the final product.  

*(Add screenshots, demo video link, or summary table.)*
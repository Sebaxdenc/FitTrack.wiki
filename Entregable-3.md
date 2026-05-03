
## Video taller 3: https://drive.google.com/file/d/1YL3QFdJC3x_szSsExSeyIY3DO1um4dyu/view?usp=sharing
## 1. Architecture & Data 
### 1.1. Deployment Diagram 
<img width="1041" height="601" alt="Arquitectura" src="https://github.com/user-attachments/assets/a42ef63e-36a2-4184-bde9-481bd797c0b7" />


The new diagram represents a clear architectural improvement over the previous version in several key aspects.

First, the updated design introduces a more explicit infrastructure perspective by modeling the system using deployment concepts such as nodes and execution environments. Instead of showing only logical components like Nginx, Django, and PostgreSQL containers, the new diagram places them within a structured environment that includes an EC2 instance running Ubuntu Server. This makes the deployment context much clearer and closer to a real production setup.

Second, the new version separates concerns more cleanly. The client side is explicitly represented as a personal computer or mobile device running a web browser, while the server side is encapsulated within the EC2 node. This distinction improves readability and helps understand where each part of the system actually runs.

Another important improvement is the abstraction level. The previous diagram focused heavily on container-level details such as Nginx reverse proxy, Gunicorn, Redis, and PostgreSQL. While useful, that level of detail can be too implementation-specific. The new diagram abstracts those details into a “Web Server: Django/Nginx” component inside a Docker container, making the architecture easier to understand at a higher level without losing essential information.

Additionally, the communication between client and server is now explicitly defined using HTTP over TCP port 80. This makes network interactions clearer compared to the previous diagram, where communication was implied but not formally described.

The database layer is also better contextualized. Instead of showing PostgreSQL as just another container, it is now represented as part of an RDS execution environment. This reflects a more realistic cloud architecture, where the database is managed separately from the application container and highlights a move toward managed services.

Finally, the new diagram improves modularity and scalability understanding. By organizing components into nodes, execution environments, and containers, it becomes easier to reason about how the system could scale, be deployed, or be modified in the future.

In summary, the new diagram shifts from a component-level view to a more structured deployment-oriented architecture, improving clarity, realism, and maintainability.

### 1.2. Component Diagram  
<img width="1091" height="461" alt="D_componentes drawio" src="https://github.com/user-attachments/assets/6afddc89-8a64-43cb-a3d3-2a1bb7e49475" />

- **USER DEVICE**

It represents the user’s environment (web browser or mobile application). Its purpose is to show the direct interaction between the end user and the platform.

**Web/Client, External API, Django Admin:** This is the starting point for the end user. It represents the browser or application used to interact with FitTrack, whether through the web interface, by consuming the external API, or by managing the system through the Django admin panel.


- **WEB SERVER**

This is the server where all the web application logic runs. Its mission is to ensure the correct functioning of the system. This node hosts the main components: Web UI, API REST, and the service layer.

**Web UI (<<frontend>>):** This is the user interface. Its function is to visually display information and capture user actions, such as registering workouts, consulting exercises, or reviewing diet plans.

**API REST (<<controller>>):** This component handles incoming requests from the client and redirects them to the appropriate service layer. It acts as an intermediary between the interface and the business logic.

**services.py / selectors.py (<<service>>):** This is the core logic of the system. It processes business rules such as creating routines, generating AI-based recommendations, and querying user data.

**ORM / models.py (<<persistence>>):** This component is responsible for communication with the database. It translates system operations into queries to PostgreSQL using Django’s ORM.


- **DATA SERVER**

This is where all system information is stored and managed. This data is necessary to provide users with their workout history, routines, diet plans, and real-time statistics.

**PostgreSQL (<<database>>):** This component is responsible for persisting and retrieving all system data, including users, exercises, routines, meals, and activity logs.


- **EXTERNAL SERVICE**

It represents the external artificial intelligence system with which FitTrack communicates. Its goal is to enhance the user experience by providing suggestions based on training and nutrition data.

**AI/ML Provider (<<external system>>):** This is the external AI service. It receives user data and returns personalized recommendations, generates food images, and provides exercise descriptions.


**COMPONENT RELATIONSHIPS**

Each of the mentioned components is a key and modular part of the system. This modularity makes them independent and simplifies maintenance in case of errors. Additionally, components interact through interfaces (visually represented as connectors and sockets). These interfaces clearly define what service a component provides and what another component requires to function. Each connection is essential for the correct operation of the application.


### 1.3. Data Model 
Abre el diagrama en otra pestaña para verlo mejor

<img width="2880" height="2510" alt="fitness_erd_v2" src="https://github.com/user-attachments/assets/19dca6e2-7d79-43db-8641-75fc565d3fdd" />

## 2. Corporate Image 
<img width="1500" height="700" alt="Screenshot 2026-05-02 at 20-04-04 FITtrack Home" src="https://github.com/user-attachments/assets/652d2528-325d-4b8b-9f89-fdf7d644d0dc" />
<img width="1500" height="700" alt="Screenshot 2026-05-02 at 20-04-10 FITtrack Dieta" src="https://github.com/user-attachments/assets/19f78447-0d51-4351-9c8c-5e0c0ed967bf" />
<img width="1500" height="700" alt="Screenshot 2026-05-02 at 20-04-14 FITtrack Rutinas" src="https://github.com/user-attachments/assets/d032b7de-c9ea-48c0-94e3-6ddb484524ea" />
<img width="1500" height="700" alt="Screenshot 2026-05-02 at 20-04-17 FITtrack Social" src="https://github.com/user-attachments/assets/3e847de4-5ba7-455d-b913-85329c013179" />
<img width="1500" height="700" alt="Screenshot 2026-05-02 at 20-12-21 FITtrack Dashboard" src="https://github.com/user-attachments/assets/bae33da6-807c-490c-811b-a941daade4b7" />




[Present the elements that determine the identity of your brand (project). Submit the Logo (it can be an 
isotype, logotype, logo, etc.), the Slogan, and the color palette. Add screenshots of the main interfaces of 
the product in which it is evident that the elements of your brand identity are already integrated]. 






## 3. Repository 
<img width="711" height="598" alt="imagen" src="https://github.com/user-attachments/assets/5eed64cf-a68f-4926-8174-7bf7170e55e1" />

The requirements are:
 - Django==5.2.6
 - djangorestframework==3.15.2
 - psycopg[binary]==3.2.12
 - gunicorn==23.0.0
 - Pillow==11.3.0
 - whitenoise
 - faker
 - openai>=1.0.0
 - python-dotenv>=1.0.0
 - requests

<img width="1051" height="878" alt="imagen" src="https://github.com/user-attachments/assets/865c7594-72a8-4866-86b3-1d8c93c01df6" />

# 4. Usability & User Experience Acceptance Test

## 4.1 General Objective of the Test

The main objective of this test is to identify the current needs of users and evaluate whether the current version of FitTrack (MVP v1.0) meets those needs.

Specifically, the test aims to evaluate:

- The ease and efficiency with which users can create their profile and provide the required information.
- The errors encountered during interaction, especially those not detected by developers.
- The level of connection and familiarity users feel with the application, ensuring a comfortable and non-tedious experience.

---

## 4.2 Scope of Evaluation

The evaluation focuses mainly on the frontend usability and user experience.

### Functionalities Evaluated:
- User registration and login
- Exercise creation
- Routine creation
- Food creation
- Social section (public routines visibility)

### Out of Scope:
- Backend internal validation
- Advanced security features
- Features not fully implemented in the MVP

---

## 4.3 Input and Output Criteria

### Input Criteria:
- User account creation (time is measured)
- PC device
- Internet connection
- Access to the web application
- Predefined test users for statistics features

### Output Criteria:
- Tasks completed without assistance
- Clear understanding of workflows
- Account creation time between 1:00 and 1:30 minutes
- Minimal confusion during interaction
- Correct frontend-backend communication

---

## 4.4 User Profile Definition

### General Characteristics:
- Age: 18–25 years
- Background: Systems Engineering students
- Technical level: Medium–High
- Device: PC
- Gym experience: Mixed (some experienced, some not)

### Users:

- Users 1 & 2: 19–20 years | ~1:20 min account creation  
- Users 3 & 4: 18–19 years | ~1:00 min  
- User 5: 18 years | ~1:22 min  
- Users 6 & 7: 19–20 years | ~2:00 min  

---

## 4.5 Success Metrics

- Task completion rate
- Time per task
- Error rate
- User satisfaction

---

## 4.6 Test Execution Results

### Users 1 & 2
- Successful account creation
- Confusion in routine creation (incorrect workflow)
- Repeated processes required
- High satisfaction
- Suggested new features

### Users 3 & 4
- Successful account creation
- Similar issues with routines and exercises
- Confusion due to UI clarity and lack of exercise knowledge
- Positive feedback on design and colors

### User 5
- Issues with password strength requirements
- Problems with routines and exercises
- High satisfaction
- Suggested clearer password rules

### Users 6 & 7
- Same issues as previous users
- High satisfaction
- Suggested checklist calendar feature

---

## 4.7 Usability Indicators

- Users identified errors easily
- Improvements needed in clarity and guidance

Planned improvements:
- Better frontend-backend integration
- Clear workflows
- Improved routine and exercise creation steps
- Better food categorization

---

## 4.8 Scales and Instruments

- Star rating system for satisfaction
- Suggestion box for feedback

---

## 4.9 Test Procedure

1. Introduction to FitTrack and objectives
2. Explanation of tasks:
   - Create account
   - Create exercise
   - Create routine
   - Create food
   - Review social section
3. Task execution
4. Observation and data collection
5. Feedback collection

---

## 4.10 Evaluator Role

Two evaluators participated:

- One recorded time and observations
- One guided the user

Minimal intervention was applied when necessary.

---

## 4.11 User Instructions

- Perform tasks naturally
- Think aloud while interacting
- Report confusion or issues
- There are no right or wrong answers

---

## 4.12 Task Results

### Users 1 & 2
- Account creation: ✅  
- Routine creation: ❌  
- Exercise creation: ✅  
- Food creation: ❌  
- Social section: ✅  

### Users 3 & 4
- Account creation: ✅  
- Routine creation: ❌  
- Exercise creation: ✅  
- Food creation: ⚠️  
- Social section: ✅  

### Users 5, 6 & 7
- Account creation: ⚠️  
- Routine creation: ❌  
- Exercise creation: ✅  
- Food creation: ❌  
- Social section: ✅  

---

## 4.13 Results Analysis

Main issues identified:

- Lack of UI clarity
- Incorrect workflow order
- Missing or unclear inputs
- Lack of user guidance

Despite this, most tasks were completed successfully.

---

## 4.14 Conclusions and Improvements

The system meets basic usability expectations but requires improvements.

### Key Improvements:
- Improve UI clarity
- Provide better guidance
- Improve password requirement communication

### Future Features:
- Checkable calendar for gym tracking
- Workout timer
- Improved routine tracking

## 5.1 Backlog

| ID | Historia de usuario / Tarea | Estado | Avance | Observaciones |
|---|---|---|---|---|
| FitTrack #3 | Filtrar ejercicios por tipo y parte del cuerpo y alimentos por valores nutricionales y otros | Tasks | Pendiente | Funcionalidad planeada para mejorar la búsqueda de ejercicios y alimentos. |
| FitTrack #5 | Control de alimentación diaria y gasto energético | Tasks | Pendiente | Permite al usuario registrar alimentación y gasto calórico diario. |
| FitTrack #7 | Ver dietas y rutinas de otros usuarios | Tasks | 20% | Se encuentra parcialmente avanzado. |
| FitTrack #8 | Ranking de ejercicios y comidas mejor valorados | Tasks | Pendiente | Funcionalidad pensada para recomendar contenido mejor calificado. |
| FitTrack #16 | Ver los detalles completos de un plan publicado | Tasks | Pendiente | Permite revisar el contenido completo de rutinas o dietas públicas. |
| FitTrack #17 | Clonar o guardar el plan | Tasks | Pendiente | Permite guardar planes de otros usuarios en el perfil propio. |
| FitTrack #1 | Perfil de usuario | No Ready | 66% | Funcionalidad en preparación, aún no lista para desarrollo completo. |
| FitTrack #4 | Comidas predeterminadas con calorías | No Ready | Pendiente | Falta preparar completamente la historia o detalles técnicos. |
| FitTrack #24 | Cambiar la paleta de colores | No Ready | Pendiente | Mejora visual pendiente de definición. |
| FitTrack #15 | Carga exitosa del feed de la comunidad | In progress | En desarrollo | Se está trabajando en mostrar rutinas y dietas públicas. |
| FitTrack #6 | HU-12 Seguimiento y estadísticas del usuario | In review | En revisión | Funcionalidad en revisión antes de marcarla como terminada. |
| FitTrack #10 | Crear el modelo de usuario en la base de datos | Done | 100% | Modelo de usuario completado. |
| FitTrack #19 | Crear perfil | Done | Completado | El sistema crea o maneja el perfil del usuario. |
| FitTrack #21 | Relación usuario-dietas o comidas | Done | Completado | Las dietas o comidas quedan asociadas al usuario. |
| FitTrack #20 | Relación usuario-ejercicios | Done | Completado | Los ejercicios quedan asociados al usuario que los crea. |
| FitTrack #2 | Rutinas de ejercicios | Done | Completado | Funcionalidad principal de rutinas marcada como terminada. |
| FitTrack #9 | Crear modelo de datos de rutinas y comidas base de datos | Done | Completado | Modelos base de datos creados. |
| FitTrack #11 | HU-11 Crear la landing page con acceso a la página de login | Done | Completado | Landing page y acceso a login completados. | 
### 5.2. Weekly Meetings 
[Record weekly meetings (each student should answer: What did you do last week? What are you going 
to do this week? Are there any obstacles in the way?). Meetings with the Product Owner must be 
recorded. Follow-up activities with project managers should be participated in and recorded]. 
<img width="1019" height="1019" alt="image" src="https://github.com/user-attachments/assets/f2076017-2524-4fda-a5f7-fb68b90bee66" />

- **SEBASTIAN ANDRES MEDINA CABEZAS**
  - **Last week:** Successfully spearheaded the integration of advanced semantic search capabilities by leveraging the Hugging Face API for embedding generation. This implementation significantly enhances the system's capability for context-aware data processing and retrieval accuracy.
  - **This week:** Pivoting towards comprehensive code consolidation and architectural standardization. My focus is on reviewing and refactoring contributions from all team members to ensure a cohesive, scalable, and high-quality codebase.
  - **Blockers:** Currently navigating significant bandwidth constraints due to an intensive workload of concurrent academic assignments and project deadlines, which has limited the available time for deep-focus development tasks.

- **Jeronimo gomez alzate**

  - **What did you do last week?**  
I made changes to the exercise creation functionality and improved the visualization of information in the application.

  - **What will you do this week?**  
This week, I implemented an AI feature to generate or improve descriptions within the system.

  - **Obstacles:**  
The main obstacle is adjusting the AI integration with the current application flow and validating that the generated descriptions are clear, useful, and consistent with the purpose of FitTrack.

- **HELLEN YANES DORIA**
  - **Last week:** I successfully integrated FitTrack with the Google Gemini API to enable image generation within the diet view. This enhancement improves the visual experience and adds dynamic content to the diet section.
  - **This week:** I will focus on improving the visualization of the food sections, including implementing interactive animations such as auto-collapsing previously opened sections when a new one is selected. Additionally, I will refine the home interface, specifically the diet-related components, to enhance usability and overall user experience.
  - **Blockers:** The main challenge was understanding how to properly integrate AI into the application. I initially attempted to use OpenAI, but encountered limitations for image generation, which led to multiple implementation failures. This required a shift to Google Gemini, which better aligned with the project’s needs.

- **Samuel Madrid Ossa**

  - **What did you do last week?**  
    I added an AI-based recommendation feature that uses the user's statistics from the last 7 days.

  - **What will you do this week?**  
    This week I have been coordinating the team to prepare for deployment.

  - **Obstacles:**  
    The main obstacle has been the limited availability of time, both mine and the team's, as well as the difficulty of finding a good free AI API.


### 5.3.

## Sprint Retrospective
- **What should we continue to do?**
  - Continue working with clear user stories.
  - Keep using GitHub Issues to organize tasks.
  - Keep commits descriptive.
  - Continue dividing the work into modules: routines, meals, exercises, profile, and dashboard.
  - Continue holding follow-up meetings to review progress and roadblocks.

- **What should we start doing?**
  - Start closing issues when a feature is finished.
  - Add more visual evidence of the MVP’s progress.
  - Conduct user testing before final delivery.
  - Better document each technical decision.
  - Use GitHub labels such as frontend, backend, documentation, bug, and enhancement.
  - Add acceptance criteria to all user stories.

- **What should we stop doing?**
  - Stop creating very general tasks without a clear owner.
  - Avoid leaving features without an updated status.
  - Do not make commits with non-descriptive messages.
  - Do not wait until the end to test integration between modules.
  - Avoid working on separate branches without frequent integration.


## 6. Sprint Review 
### 1. Pitch from a single team member. 
### 2. Demo of functionality by members, they must be the most representative of the problem. Present the 
requirements developed for this Sprint, remembering that they must be those of greatest value to the final 
product.] 
Note: Review is made during class time.
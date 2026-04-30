
## Video taller 3: https://drive.google.com/file/d/1YL3QFdJC3x_szSsExSeyIY3DO1um4dyu/view?usp=sharing
## 1. Architecture & Data 
### 1.1. Deployment Diagram 
<img width="1041" height="601" alt="Arquitectura" src="https://github.com/user-attachments/assets/a42ef63e-36a2-4184-bde9-481bd797c0b7" />



[Improve your Deployment Diagram by considering the requirements of this sprint. This diagram 
illustrates the integration of various system elements, including software, hardware, and networks, to 
achieve the necessary functionality. Use draw.io, GenMyModel (or similar), ensuring strict adherence to 
the graphical notation standards of UML. For each node, detail the technologies to be used, including 
names and, if applicable, versions of those technologies. Indicate explicitly (with text or in the diagram 
itself) what changes were made (if any). 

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
[Improve your Relational Database Model (RDS). This diagram should be designed using 
GenMyModel and adhere to the graphical notation rules for RDSs. Indicate explicitly (with text or in 
the diagram itself) what changes were made (if any).
## 2. Corporate Image 
[Present the elements that determine the identity of your brand (project). Submit the Logo (it can be an 
isotype, logotype, logo, etc.), the Slogan, and the color palette. Add screenshots of the main interfaces of 
the product in which it is evident that the elements of your brand identity are already integrated]. 
## 3. Repository 
[Update the GitHub repository with commits from each team member. Ensure that each commit includes 
descriptive and clear comments. 
In the requirements.txt file, list all required libraries that need to be installed before executing the 
program  
In the README file, include instructions for running the program, along with any necessary commands 
and their respective parameters.] 
## 4. Usability & User Experience Acceptance Test 
[Design and execution of an acceptance test to evaluate the usability and user experience of the system. 
The deliverable must include both the test design and the results obtained from applying the test to at least 
two end users.] 
### 4.1 System Information 
-System Name: FitTrack
-Version: MVP v1.0
### 4.2 General Objective of the Test 
The overall objective of this test is to evaluate whether end users can interact with FitTrack clearly, quickly, and satisfactorily to perform key tasks such as registering, logging in, viewing workouts, creating exercises, and creating workouts.

The test aims to measure:

- How easy it is to learn how to use the system.
- How quickly users can complete basic tasks.
- How many errors the user makes while navigating.
- How satisfied the user is with the overall experience.

The following will not be evaluated in this test:

- The Django admin panel.
- Internal database tests.
- Advanced security.
- Performance with many users connected at the same time.
- Future external integrations.
- Features that are not yet fully implemented in the MVP.

### 4.3 Scope of Evaluation 
● Functionalities / Modules to Evaluate: 
List the main modules or features that will be tested (e.g., login, dashboard, core workflows, data 
entry, navigation). 
● Out of Scope Functionalities: 
Clearly specify which parts of the system will NOT be evaluated in this test (e.g., admin panel, 
future features, external integrations).
### 4.4 Input and Output Criteria 
● Input Criteria: 
Define the data, conditions, or prerequisites required to execute the test (e.g., test accounts, 
predefined tasks, devices used, internet connection). 
● Output Criteria: 
Define the expected outcomes (e.g., successful task completion, time thresholds, user satisfaction 
levels, error rates). 
### 4.5 User Profile Definition 
● Type of User to Evaluate: 
Define the target user (e.g., end-user, administrator, guest). 
● Relevant User Characteristics: 
Age range 
Technical skills level 
Experience with similar systems 
Context of use (mobile, desktop, environment) 
### 4.6 Success Metrics 
Define measurable criteria to determine whether the system meets usability expectations. Examples: 
● Task completion rate (%) 
● Time on task (seconds/minutes) 
● Error rate 
● User satisfaction score 
### 4.7 Usability Indicators 
Include indicators such as: 
● Learnability 
● Efficiency 
● Error prevention and recovery 
● Memorability 
● User satisfaction 
### 4.8 Scales and Instruments 
Specify the tools used to measure usability, for example: 
● Likert scale (1–5) for satisfaction 
● System Usability Scale (SUS) 
● Custom questionnaire 
● Observation checklist 
### 4.9 Test Procedure Description 
Describe step-by-step how the test will be conducted: 
1. Introduction and briefing to the user 
2. Explanation of tasks 
3. Execution of tasks by the user 
4. Observation and data collection 
5. Post-test questionnaire/interview 
### 4.10 Evaluator Role 
Define the responsibilities of the evaluator: 
● Guide the session 
● Provide instructions 
● Observe user behavior 
● Record metrics and incidents 
● Avoid influencing user decision 
### 4.11 Instructions for the User 
Provide clear instructions, for example: 
● Perform tasks naturally as you would in a real scenario 
● Think aloud while interacting with the system 
● Report any confusion or difficulty 
● There are no right or wrong answers 
### 4.12 Test Execution Results (Minimum Two Users) 
You must apply the designed test to at least two (2) end users and report the results. 
For each user, include: 
User 1 
Profile description 
Tasks performed 
Metrics collected (time, errors, completion rate) 
Usability scores (e.g., SUS or Likert) 
Observations and issues encountered 
User 2 
Profile description 
Tasks performed 
Metrics collected 
Usability scores 
Observations and issues encountered 
### 4.13 Results Analysis 
Provide a comparative analysis of both users: 
Common usability issues 
Differences in performance 
Strengths of the system 
Critical pain points 
### 4.14 Conclusions and Improvement Opportunities 
Summarize: 
Whether the system meets usability expectations 
Key improvements to implement 
Prioritized recommendations for future iterations 
## 5. Project Management 
### 5.1. Backlog 
[Requirements in the requested structure and with acceptance criteria, updated status, tasks and 
responsible individuals.] 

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
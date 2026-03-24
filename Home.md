# FitTrack — Software Requirements Specification (SRS)

> **Course:** ST0251  
> **Team:** FitTrack  
> **Semester:** 2026-1  
> **Repository:** https://github.com/Sebaxdenc/FitTrack  

---

## 1. Introduction

FitTrack es una aplicación móvil diseñada para democratizar el bienestar integral, unificando la gestión de la actividad física y la nutrición en una sola plataforma. El propósito de este sistema es eliminar la fragmentación entre el ejercicio y la dieta, proporcionando a los usuarios herramientas interactivas para el seguimiento de rutinas, control de ingesta calórica, descubrimiento de planes comunitarios y adquisición guiada de implementos deportivos.



### 1.1 Product perspective
FitTrack is a software system focused on fitness and nutrition tracking.  
It allows users to register workouts, configure routines, and monitor daily food intake with nutritional information.

**System interfaces**
- **User interface:** Mobile/Web screens for login, routines, workout logs, meals, profile, rankings.
- **System/software interface:** Backend API and database.
- **Hardware interface:** Smartphone or web browser device.
- **Communication interface:** HTTPS internet connection.
- **Operational environment:** [e.g., Android/Web browser + backend server].
- **Memory/storage constraints:** [if any].
- **Design constraints:** [if any].

### 1.2 Product functions
Main system functions include:
- User authentication and profile management.
- Workout routine creation and management.
- Exercise filtering and workout session logging.
- Daily meal registration and nutritional tracking.
- Daily calorie-burn goals and progress tracking.
- Community features (public routines/diets and rankings).

### 1.3 User characteristics
- Users with basic to intermediate digital skills.
- People interested in fitness progress and nutrition monitoring.
- Users requiring intuitive and fast mobile interactions.

### 1.4 Limitations
- Initial version focused on MVP scope.
- Nutritional data catalog may start with predefined meals.
- Some social/recommendation features may be iterative.
- Internet connection required for synchronized data and community features.

---

## 2. References

-

---

## 3. Specific requirements

### 3.1 Functional requirements

> Format: **FR-ID | Name | Description | Priority**

| ID | Name | Description | Priority |
|---|---|---|---|
| FR01 | User registration | The system shall allow users to create an account with name, email, and password. | High |
| FR02 | User login | The system shall allow registered users to log in securely. | High |
| FR03 | Profile view | The system shall allow users to view their profile data and progress. | Medium |
| FR04 | Edit profile | The system shall allow users to update profile information. | Medium |
| FR05 | Create routine | The system shall allow users to create workout routines. | High |
| FR06 | Add exercises to routine | The system shall allow users to add exercises to routines. | High |
| FR07 | Routine parameters | The system shall allow users to define sets/reps/rest per exercise. | High |
| FR08 | List routines | The system shall display user-created routines. | High |
| FR09 | Filter exercises | The system shall filter exercises by muscle group/type. | High |
| FR10 | Start workout session | The system shall allow users to start a workout from a routine. | High |
| FR11 | Log performed sets | The system shall record reps/weight/rest for performed sets. | High |
| FR12 | End workout session | The system shall allow users to finish and save a workout session. | High |
| FR13 | Workout history | The system shall display workout history by date. | High |
| FR14 | Predefined meals | The system shall display predefined meals with calories and carbs. | High |
| FR15 | Register daily meals | The system shall allow users to register consumed meals per day. | High |
| FR16 | Daily calories consumed | The system shall calculate total daily consumed calories. | High |
| FR17 | Daily burn goal | The system shall allow users to define daily calorie-burn goals. | High |
| FR18 | Goal progress | The system shall display progress toward daily burn goal. | High |
| FR19 | Public routines/diets | The system shall allow users to view public routines/diets from others. | Medium |
| FR20 | Rankings | The system shall display top-rated exercises and meals. | Medium |
| FR21 | Sports implement recommendations | The system shall display suggested sports equipment. | Low |
| FR22 | Daily balance summary | The system shall show consumed vs burned calories summary. | Medium |

---

### 3.2 Usability requirements

| ID | Requirement |
|---|---|
| UR01 | The system should allow users to log a meal in no more than 3 interactions. |
| UR02 | Main navigation responses should be under 2 seconds in normal network conditions. |
| UR03 | UI components shall be visually consistent across core modules. |
| UR04 | Input validation messages shall be clear and actionable. |
| UR05 | A new user shall create a first routine in under 5 minutes without external help. |

---

### 3.3 Logical database requirements

| ID | Requirement |
|---|---|
| DR01 | The logical model shall include User, Profile, Exercise, Routine, RoutineExercise, WorkoutSession, WorkoutSet, Meal, MealLog, DailyGoal entities. |
| DR02 | The model shall enforce 1:N relationship between User and Routine. |
| DR03 | The model shall enforce N:M relationship between Routine and Exercise via RoutineExercise. |
| DR04 | Referential integrity must be enforced through foreign keys. |
| DR05 | The database shall preserve historical workout and meal logs per user. |

---

### 3.4 Constraints

| ID | Constraint |
|---|---|
| CO01 | Development and evidence must be maintained in GitHub repository and Wiki. |
| CO02 | The first delivery must prioritize MVP scope. |
| CO03 | User credentials must not be stored in plain text. |
| CO04 | The system must support standard mobile/web usage environment. |
| CO05 | Requirements must remain traceable through unique IDs (FR, UR, DR, CO). |

---
## 4. Project Management

### 4.1 Top 10 requirements in GitHub Project
- Link to board: [Board](https://github.com/users/Sebaxdenc/projects/3)
- Evidence/screenshots: <img width="1918" height="900" alt="image" src="https://github.com/user-attachments/assets/a590404c-d147-4320-ba3c-def907ac3fb1" />

### 4.2 Weekly meetings

#### Week [N]
- **HELLEN YANES DORIA**
  - Last week: Based on the designed mockup, I developed it in Figma to visualize how the application screens would look. Additionally, I participated in team meetings to discuss the project delivery and completed my assigned part of the project video.
  - This week: I will support the project's progress based on the team’s decisions, helping with design adjustments and any tasks defined during our meetings.
  - Blockers: Limited time availability to work on the project.

- **ISABELLA BEJARANO LOPEZ**

  -Last week: the last week i was designed the main page of the project,also generating ideas for the other designs that of the other pages. i was also editing and planning the script for the presentation video of the app
  - This week: this week we are going to start designing the project database of the data that we are goning to store and also making the designs of the other pages 
  - Blockers: we has not defined which environmental indicators will be tracked (water,co2)
- **SAMUEL MADRID OSSA**
  - Last week: I created the initial tasks to start designing the product.
  - This week: We discussed as a team how the database models should be structured.
  - Blockers: Limited time availability for the project and lack of knowledge about design patterns for collaborative development in Django.

- **SEBASTIAN ANDRES MEDINA CABEZAS**
  - Last week: I worked on defining the core User Stories and refining the product backlog for our fitness application. I also helped establish the overall system architecture.
  - This week: I am focusing on the backend setup. I am configuring the local development environment (Python, pip, and system paths) and structuring the deployment architecture.
  - Blockers: I faced some minor technical difficulties setting up the system environment variables for the backend tools, but I am currently resolving them to ensure a smooth development workflow.

- **JEERONIMO GOMEZ ALZATE**
  - Last week: Last week, I defined the requirements and certain concepts of the application. 
  - This week: This week, I am dividing up the requirements for delivery and developing several of them, also reviewing them. 
  - Blockers: I didn't have anything that blocked my path, so to speak, but I did have difficulty getting started with the database functionalities.

### 4.3 Retrospective

#### Continue
- Let's continue with the group brainstorming sessions and planning before doing anything. 

#### Start
- We should start giving the code real shape and brainstorming ideas within the team for possible improvements to our idea.

#### Stop
- Let's stop with the practice of only having 10-minute meetings because we leave many issues unaddressed and to delve deeper into the project.

### 4.4 Class assignments
- https://github.com/[Horizonte4/taller1-PI1-2026-1
- [Assignment 2 link/evidence]
- [Assignment 3 link/evidence]

---


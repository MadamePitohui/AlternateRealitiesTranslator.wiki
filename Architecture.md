# Architecture

## Purpose
This section details the overall system architecture of the **ART (Alternate Realities Translator)** application. It explains how the frontend and backend components are structured and how they interact to support authentication, lessons, XP tracking, and user progress.

---

## Architecture Diagram
The diagram below provides a high-level view of the ART system architecture, showing the interaction between the FlutterFlow frontend and Firebase backend services.

<img width="1437" height="491" alt="image" src="https://github.com/user-attachments/assets/eefc34c6-c5e1-4971-88eb-4ab47819d4e9" />

---

## Frontend Architecture

The frontend of ART is built using **FlutterFlow**, a low-code platform based on Flutter. The frontend is responsible for handling user interaction, navigation, and presentation of learning content.

### Key Responsibilities
- User signup and login flow
- Profile setup and profile display
- Lesson navigation and completion
- XP and level progress visualization
- Celebration screens for achievements
- Access to external learning resources

### Major Screens
- Signup / Login
- Profile Setup
- Profile Page
- Home Page
- Lessons (ASL / BSL)
- Celebration Page
- Sign Dictionary
- Text-to-Sign
- External Sources

### State Management
- **App State** is used for global data such as XP, level, and authentication state.
- **Page State** is used for temporary UI values and transitions.

The frontend communicates with backend services using FlutterFlow’s built-in Firebase integrations.

---

## Backend Architecture

The backend of ART is implemented using **Firebase**, providing a serverless architecture that manages authentication, data storage, media storage, and backend logic.

### Firebase Services

#### Firebase Authentication
- Manages user signup and login
- Assigns a unique user ID to each authenticated user

#### Firestore Database
- Stores structured application data
- Main collections include:
  - `users`
  - `lessons`
  - `progress`
  - `xp`

#### Firebase Storage
- Stores media assets such as profile images and learning resources

#### Cloud Functions
- Handles server-side logic that should not run on the client
- Used for:
  - XP calculation
  - Level progression
  - Triggering celebration events

---

## Data Flow Summary
1. The user interacts with the FlutterFlow frontend.
2. Authentication requests are handled by Firebase Authentication.
3. User data and progress are read from and written to Firestore.
4. Media files are uploaded to Firebase Storage.
5. XP and level logic are processed by Cloud Functions.
6. Updated data is returned to the frontend and reflected in the UI.

---

## Summary
ART follows a modern frontend–backend architecture using FlutterFlow and Firebase. This design separates user interface concerns from backend logic, enabling scalability, maintainability, and real-time updates for an engaging learning experience.










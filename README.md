# QuickKick ⚽

**QuickKick** is a full-stack web application designed to manage and follow futsal matches in real time. It allows organizers to manage teams, schedules, and live scores while separating local scorer-table controls from public real-time broadcasting.

It was developed specifically for the **Memorial Futsal Tournament "Andrej Mitev"**, serving **2,300+ visitors** and streamlining match-day logistics and the spectator experience.

🔗 **Live Demo:** [turnirandrej.vercel.app](https://turnirandrej.vercel.app)

---
![Project Screenshot](images/visitors.png)

## Features

### ✅ Team & Player Management
- Add, edit, and delete futsal teams  
- Assign players to teams with detailed player profiles (name, goals, matches etc.)

### ✅ Match Management
- Create, update, delete, and view matches  
- Filter matches by status: `SCHEDULED`, `PLAYING`, or `FINISHED`  
- Start matches with configurable settings:
  - Half-time duration  
  - Pause time between halves  
  - Timeout duration  

### ✅ Real-Time Match Tracking (WebSockets)
- **Live Spectator Updates:** Instant score, foul, timer, period, and match status updates pushed from Spring Boot to spectators via **STOMP over SockJS** (`/topic/playing-matches/{id}`)
- **Visual & Audio Alerts:** Automatic highlight animation and goal sound notification triggered when a goal is scored
- **Dual-Screen Control & Display:** Separate admin control panel (`ControlPanel`) and scoreboard/stopwatch display (`StopWatch`) synchronized locally via the `BroadcastChannel` API for zero-latency operation at the scorer's table

### ✅ Statistics & Analytics
- Group-based standings for teams (wins, draws, losses, points, goals scored/conceded)  
- Real-time and cumulative match stats  
- Top 10 scorers leaderboard  
- Match history tracking for players and teams  

### ✅ UX & Admin Tools
- Intuitive admin panel for managing all data  
- Smart match sorting  
- Macedonian language support (MK localization)   

### 🛠️ Planned & Advanced  
- Future UI improvements  

---

## 🏗️ Architecture Overview

QuickKick separates **local scorer-table control** from **public real-time broadcasting**:

1. **Scorer's Table (`ControlPanel` ↔ `StopWatch`):** Uses the browser's `BroadcastChannel` API for instant local synchronization without network latency.
2. **Backend Persistence & Broadcasting:** Match events send REST requests to **Spring Boot**, which persists changes in **PostgreSQL** and broadcasts a lightweight `LiveMatchUpdateDto` to `/topic/playing-matches/{id}`.
3. **Spectator View (`LiveMatchStatistics`):** Loads initial match state via REST and subscribes to the STOMP WebSocket topic for real-time updates with automatic reconnection.

---

## 🧱 Tech Stack

- **Frontend:** React, React Router, Axios, `@stomp/stompjs`, `sockjs-client`, CSS  
- **Backend:** Java, Spring Boot, Spring Security, Spring Data JPA, Spring WebSocket (STOMP/SockJS)  
- **Database:** PostgreSQL  
- **Hosting:** Vercel (Frontend), Render (Backend)  

---

## 🚀 Getting Started Locally

### Backend

1. Clone the repository:
   ```bash
   git clone [https://github.com/nikol4e2/QuickKickApp.git](https://github.com/nikol4e2/QuickKickApp.git)
   cd QuickKickApp
   ```
2. Make sure PostgreSQL is set up and configured in `src/main/resources/application.properties`.
3. Open `pom.xml` in your IDE and run the Spring Boot application (or run `mvn spring-boot:run`).
   The backend starts on `http://localhost:8080` with the WebSocket endpoint at `/ws`.

### Frontend

1. Navigate to the frontend directory:
   ```bash
   cd frontend
   ```
2. Install dependencies:
   ```bash
   npm install
   ```
3. Start the frontend:
   ```bash
   npm start
   ```
   The frontend runs on `http://localhost:3000`.

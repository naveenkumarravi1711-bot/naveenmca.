# 🚀 Project Structure & How to Run

The project has been separated into `frontend` and `backend` for better organization.

## 📁 Directory Structure
- **`frontend/`**: The React Native / Expo mobile application.
- **`backend/`**: The Node.js Express server connected to PostgreSQL.
- **`backend-java/`**: (Old) Spring Boot backend files (retained for reference).

---

## 🏃‍♂️ How to Run the App

You can now start both the frontend and backend from the root directory or by navigating into their respective folders.

### 1. Start the Backend (Spring Boot Server)
Open a terminal and run:
```bash
npm run backend
```
*Or manually:*
```bash
cd backend
./apache-maven-3.9.6/bin/mvn.cmd spring-boot:run
```

### 2. Start the Frontend (Expo Mobile App & Web)
Open a **new** terminal and run:

**For Mobile App (Expo Go):**
```bash
npm run frontend
```
*Or:* `npm run android` / `npm run ios`

**For Web Browser:**
```bash
npm run web
```

---

## 🛠 Prerequisites & Installation

If you are running the project for the first time:

1. **Install all dependencies:**
   ```bash
   npm run install:all
   ```

2. **Database Setup:**
   Ensure your PostgreSQL server is running and the database matches the configuration in `backend/src/main/resources/application.properties`.

---

## 📱 Testing on Mobile vs Web
- **Web**: Access via `http://localhost:8081` (or the port shown in terminal). It automatically connects to `localhost:8080` for the backend.
- **Mobile**: Use Expo Go. It automatically connects to the computer's local IP (configured in `api.js`). Ensure both devices are on the same Wi-Fi.

---

Happy Coding! 🚀

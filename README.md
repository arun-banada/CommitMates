# CommitMates

CommitMates is a full-stack platform designed to help students form the perfect teams for hackathons and academic projects through an AI-powered matching system.

## Tech Stack
- **Backend**: Java 17, Spring Boot, Spring Security (JWT), Spring Data JPA, MySQL
- **Frontend**: React (Vite), Tailwind CSS, React Router, Axios

## Prerequisites
- Java 17 or higher
- Maven
- Node.js (v18+)
- MySQL Server running on `localhost:3306` (Credentials: `root` / `root`)

## Setup Instructions

### 1. Backend Setup
1. Ensure your local MySQL server is running.
2. Navigate to the backend directory:
   ```bash
   cd commitmates-backend
   ```
3. Run the Spring Boot application (the database `commitmates_db` and tables will be created automatically):
   ```bash
   .\mvnw.cmd spring-boot:run
   ```
   The backend will run on `http://localhost:8080`.

### 2. Frontend Setup
1. Open a new terminal and navigate to the frontend directory:
   ```bash
   cd commitmates-frontend
   ```
2. Install dependencies:
   ```bash
   npm install
   ```
3. Start the Vite development server:
   ```bash
   npm run dev
   ```
   The frontend will run on `http://localhost:5173`.

## Core Features
- **Intelligent Matching**: Uses a weighted scoring algorithm to match students based on skills, experience level, and availability.
- **Project Discovery**: Browse a central board of projects and team requests.
- **Secure Authentication**: Uses JWT and BCrypt for robust session and password security.
- **Modern UI**: A responsive, animated, dark-mode design using Tailwind CSS.

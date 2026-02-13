# Project Setup

## Requirements

### Backend
- Java 17+
- Maven (or use included Maven wrapper)

### Frontend
- Node.js 18+
- npm

## Installation

### 1. Clone the Repository
```bash
git clone https://github.com/hvpham-yorku/project-group-1-prym.git
cd project-group-1-prym
```
**You need to separate terminals for steps 2 and 3, one for the frontend and one for the backend**
### 2. Start the Backend
```bash
cd backend
.\mvnw spring-boot:run    # For Windows
./mvnw spring-boot:run    # For Mac/Linux
```

Backend runs on: http://localhost:8080

### 3. Start the Frontend
```bash
cd uiserver
npm install
npm run dev
```

Frontend runs on: http://localhost:5173

## Troubleshooting

### "mvn not recognized"
Use the Maven wrapper instead: `.\mvnw` (Windows) or `./mvnw` (Mac/Linux)

### Port already in use
Kill the process using the port or change the port in configuration files.
# 🚀 React + Spring Boot Integration (Experiment 8)

This project demonstrates the integration of a **React frontend** with a **Spring Boot backend** to build a full-stack web application.

---

## 📌 Project Overview

- 🔹 Frontend: React (UI)
- 🔹 Backend: Spring Boot (REST API)
- 🔹 Communication: HTTP (REST APIs using Axios/Fetch)
- 🔹 Purpose: Learn full-stack integration between React and Java backend

---

## 🛠️ Tech Stack

### Frontend
- React.js
- JavaScript (ES6+)
- HTML5, CSS3
- Axios / Fetch API

### Backend
- Spring Boot
- Java
- REST Controllers
- Maven

---

## 📂 Project Structure

```
react_springerboot_exp8/
│
├── frontend/        # React Application
│   ├── src/
│   ├── public/
│
├── backend/         # Spring Boot Application
│   ├── src/main/java/
│   ├── src/main/resources/
│
└── README.md
```

---

## ⚙️ Setup Instructions

### 🔹 1. Clone the Repository
```bash
git clone https://github.com/AnuragSingh0405/react_springerboot_exp8
cd react_springerboot_exp8
```

---

### 🔹 2. Run Backend (Spring Boot)
```bash
cd backend
mvn spring-boot:run
```

📍 Backend runs on:  
http://localhost:8080

---

### 🔹 3. Run Frontend (React)
```bash
cd frontend
npm install
npm start
```

📍 Frontend runs on:  
http://localhost:3000

---

## 🔗 API Integration

React sends HTTP requests to Spring Boot APIs, and the backend returns JSON responses.

Example:
```javascript
fetch("http://localhost:8080/api/data")
  .then(res => res.json())
  .then(data => console.log(data));
```

---

## ✨ Features

- ✅ React UI connected to backend
- ✅ REST API communication
- ✅ JSON data exchange
- ✅ Basic full-stack architecture

---

## 🧪 Learning Outcomes

- Understand frontend-backend communication
- Learn REST API integration
- Work with React and Spring Boot together
- Build full-stack applications

---

## 🚧 Future Improvements

- Add database (MySQL / MongoDB)
- Implement authentication (JWT)
- Improve UI/UX
- Deploy on cloud (AWS / Heroku)

---

## 👨‍💻 Author

**Anurag Singh**  
GitHub: https://github.com/AnuragSingh0405

---

## 📄 License

This project is for educational purposes.

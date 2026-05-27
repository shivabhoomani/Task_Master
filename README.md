# TaskMaster – Task Management Web Application

TaskMaster is a full-stack task management web application designed to help users efficiently organize, track, and manage tasks through an interactive Kanban-style workflow system. The application supports secure authentication, role-based access control, and real-time collaboration features.

---

## Features

- User Authentication using JWT
- Role-Based Access Control (RBAC)
- Create, Update, Delete Tasks
- Kanban Board for Task Tracking
- Responsive UI for Desktop and Mobile
- Real-Time Workflow Management
- Secure Backend APIs
- Scalable MERN Stack Architecture

---

## Tech Stack

### Frontend
- React.js
- JavaScript
- HTML5
- CSS3
- Bootstrap

### Backend
- Node.js
- Express.js

### Database
- MongoDB

### Authentication & Security
- JWT (JSON Web Tokens)

---

## Project Structure

```bash
TaskMaster/
│
├── client/          # Frontend React Application
├── server/          # Backend Express Server
├── routes/          # API Routes
├── models/          # MongoDB Models
├── controllers/     # Business Logic
├── middleware/      # Authentication Middleware
├── config/          # Database Configuration
└── README.md
```

---

## Installation

### Clone the Repository

```bash
git clone https://github.com/your-username/TaskMaster.git
cd TaskMaster
```

---

## Backend Setup

### Navigate to Server Folder

```bash
cd server
```

### Install Dependencies

```bash
npm install
```

### Create Environment File

Create a `.env` file inside the `server` directory.

```env
PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_secret_key
```

### Start Backend Server

```bash
npm start
```

---

## Frontend Setup

### Navigate to Client Folder

```bash
cd client
```

### Install Dependencies

```bash
npm install
```

### Start Frontend

```bash
npm start
```

---

## Usage

- Register/Login to access the dashboard
- Create tasks and organize them into Kanban columns
- Update task status dynamically
- Collaborate with multiple users
- Manage task workflows efficiently

---

## Future Enhancements

- Drag and Drop Support
- Real-Time Notifications
- Team Collaboration Chat
- File Attachments
- Dark Mode
- Calendar Integration

---

## Screenshots

_Add screenshots of your application here._

---

## API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | /api/auth/register | Register User |
| POST | /api/auth/login | Login User |
| GET | /api/tasks | Fetch Tasks |
| POST | /api/tasks | Create Task |
| PUT | /api/tasks/:id | Update Task |
| DELETE | /api/tasks/:id | Delete Task |

---

## Author

### Shiva Bhoomani

- GitHub: https://github.com/shivabhoom
- LinkedIn: https://in.linkedin.com/in/shiva-bhoomani-5637062bb

---

# 🎓 College Event Management System

## 📌 Project Overview

The College Event Management System is a full-stack web application designed to simplify the management of college events and student registrations.

The system provides a centralized platform where students can explore upcoming events, view event details, register for events, and manage their registrations. Faculty members can create and manage events and view registered participants.

The project replaces traditional methods such as paper forms, notice boards, and manual spreadsheets with a digital event management platform.

## ✨ Features

### Student Module
- Student registration and login.
- Browse available and upcoming events.
- View event descriptions, dates, venues, and categories.
- Register for events.
- Cancel event registrations.
- View registered events.

### Faculty Module
- Faculty login.
- Create new events.
- Update existing event details.
- Delete events.
- View registered students and participant lists.

### System Features
- Role-based access control.
- Responsive user interface.
- REST API integration.
- MySQL database integration.
- Input validation.
- Centralized event and registration management.

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| React.js | Frontend development |
| Vite | Frontend build tool |
| HTML5 | Web page structure |
| CSS3 | Styling and responsive layouts |
| JavaScript | Application logic |
| Node.js | Backend runtime |
| Express.js | REST API development |
| MySQL | Database management |
| Git and GitHub | Version control |

## 🏗️ System Architecture

```text
       Student / Faculty
              |
              v
     React.js + Vite Frontend
              |
              v
     Node.js + Express API
              |
              v
         MySQL Database
```

## 🗄️ Database Overview

The database manages the following information:

- User accounts and roles.
- Event details.
- Student registrations.
- Event participants.

Relationships between users, events, and registrations help maintain consistent records.

## 📋 Event Categories

- Technical workshops
- Hackathons
- Seminars
- Cultural programmes
- Sports competitions
- Academic activities

## ⚙️ Prerequisites

Install the following software before running the project:

- Node.js and npm
- MySQL Server or XAMPP
- Git
- Visual Studio Code (optional)
- A modern web browser

## 🚀 Installation and Setup

### Step 1: Clone the Repository

```bash
git clone https://github.com/2498Muskan/College-Event-Management.git
cd College-Event-Management
```

### Step 2: Set Up the Database

1. Start MySQL using XAMPP or your local MySQL server.
2. Open phpMyAdmin or MySQL Workbench.
3. Create the database required by the backend.
4. Import the project's SQL schema if provided.
5. Configure the database connection using your local credentials.

### Step 3: Run the Backend

Open a terminal in the backend folder containing `package.json`.

```bash
npm install
```

Configure the environment variables according to the backend configuration, including the MySQL connection settings.

Check the available scripts:

```bash
npm run
```

Start the backend using the appropriate script defined in `package.json`.

### Step 4: Run the Frontend

Open another terminal in the frontend folder containing `package.json`.

```bash
npm install
npm run dev
```

### Step 5: Open the Application

Open the local URL displayed in the frontend terminal.

Vite commonly uses:

http://localhost:5173

Make sure the backend server and MySQL are running while using the application.

## 🔄 Application Workflow

### Student Workflow

1. Register or log in.
2. Browse available events.
3. Select an event.
4. View event details.
5. Register for the event.
6. View or cancel the registration.

### Faculty Workflow

1. Log in as faculty.
2. Access event management.
3. Create or update events.
4. View participant lists.
5. Manage existing events.

## 📸 Screenshots

Add screenshots of the following pages:

- Home page
- Student registration and login
- Event listing page
- Event details page
- Student dashboard
- Faculty dashboard
- Event management page
- Participant list

## 🎯 Project Objectives

- Digitize college event management.
- Reduce manual registration work.
- Improve communication between students and faculty.
- Maintain organized event and participant records.
- Make event information easily accessible.
- Simplify event creation and management.

## 🔮 Future Enhancements

- Email notifications and event reminders.
- QR code-based attendance.
- Event feedback and ratings.
- Certificate generation.
- Calendar integration.
- Event analytics and reporting.

## 🤝 Contributing

Contributions are welcome. Fork the repository, create a new branch, make your changes, and submit a pull request.

## 🔗 GitHub Repository

(https://github.com/2498Muskan/College-Event-Management/tree/main)

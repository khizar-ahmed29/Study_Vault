# StudyVault - Study Notes Sharing Application

## Description

StudyVault is a Flutter-based mobile application designed to help students create, organize, and manage their study notes efficiently. The application provides a user-friendly interface for adding, viewing, editing, deleting, searching, and favoriting notes.

The project follows a client-server architecture, where the frontend is developed using Flutter and Dart, while the backend is built using Node.js and Express.js with MySQL as the database. REST APIs are used to facilitate communication between the frontend and backend.

---

## Features

### User Authentication

* User Registration (Signup)
* User Login
* Secure User Data Management

### Notes Management

* Create New Notes
* View Note Details
* Edit Existing Notes
* Delete Notes
* Search Notes by Title or Subject
* Mark Notes as Favorite

### User Interface

* Clean and Responsive Design
* Light Mode and Dark Mode Support
* Flutter Logo Branding
* Easy Navigation Between Screens

### Backend Features

* RESTful API Architecture
* MySQL Database Integration
* CRUD Operations for Notes
* User Authentication APIs

---

## Technologies Used

### Frontend

* Flutter
* Dart

### Backend

* Node.js
* Express.js

### Database

* MySQL

### API Testing

* Postman

### Development Tools

* Android Studio
* Visual Studio Code
* MySQL Workbench

---

## Project Structure

### Frontend

```text
lib/
├── main.dart
├── login_screen.dart
├── signup_screen.dart
├── notes_screen.dart
├── add_note_screen.dart
└── note_detail.dart
```

### Backend

```text
StudyVault_Backend/
├── server.js
├── db.js
├── routes/
│   ├── auth.js
│   └── notes.js
├── package.json
└── node_modules/
```

---

## Setup Instructions

### Prerequisites

Make sure the following software is installed:

* Flutter SDK
* Dart SDK
* Node.js
* MySQL Server
* MySQL Workbench
* Android Studio
* Visual Studio Code
* Postman

---

## Frontend Setup

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/StudyVault.git
```

### 2. Navigate to Project Directory

```bash
cd StudyVault
```

### 3. Install Dependencies

```bash
flutter pub get
```

### 4. Run the Application

```bash
flutter run
```

---

## Backend Setup

### 1. Navigate to Backend Folder

```bash
cd StudyVault_Backend
```

### 2. Install Dependencies

```bash
npm install
```

### 3. Configure Database

Create a MySQL database:

```sql
CREATE DATABASE studyvault;
```

Create the required tables:

```sql
CREATE TABLE users (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100),
    email VARCHAR(100) UNIQUE,
    password VARCHAR(255)
);

CREATE TABLE notes (
    id INT AUTO_INCREMENT PRIMARY KEY,
    title VARCHAR(255),
    subject VARCHAR(255),
    details TEXT,
    favorite BOOLEAN DEFAULT FALSE,
    user_id INT,
    FOREIGN KEY (user_id) REFERENCES users(id)
);
```

### 4. Configure Database Connection

Update the MySQL credentials in `db.js`.

### 5. Start the Server

```bash
node server.js
```

or

```bash
npx nodemon server.js
```

The server will start on:

```text
http://localhost:5000
```

---

## API Endpoints

### Authentication APIs

| Method | Endpoint     | Description         |
| ------ | ------------ | ------------------- |
| POST   | /auth/signup | Register a new user |
| POST   | /auth/login  | Login existing user |

### Notes APIs

| Method | Endpoint   | Description    |
| ------ | ---------- | -------------- |
| GET    | /notes     | Get all notes  |
| POST   | /notes/add | Add a new note |
| PUT    | /notes/:id | Update a note  |
| DELETE | /notes/:id | Delete a note  |

---

## Future Enhancements

* PDF Upload and Download Support
* Cloud Storage Integration
* User Profile Management
* Note Sharing Functionality
* Push Notifications
* Admin Dashboard
* Firebase Authentication

---

## Author

**Khizar Ahmed**

---

## License

This project is developed for educational and academic purposes.

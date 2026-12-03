# 🎓 Merit List Management System

A web-based application designed to simplify student record management, subject management, marks entry, and merit list generation. The system provides a centralized dashboard to manage student academic information and organize merit rankings.

Built using **React, TypeScript, Vite, Firebase, and Tailwind CSS**.

## 🚀 Project Overview

The Merit List Management System helps educational institutions manage student information and academic records efficiently. It provides an organized interface for maintaining student details, managing subjects, recording marks, and generating merit lists.

The application uses Firebase Authentication for login and Cloud Firestore for storing student records and application data.

## 🛠️ Technologies Used

- **Frontend:** React.js, TypeScript
- **Build Tool:** Vite
- **Styling:** Tailwind CSS
- **Backend / Database:** Firebase Firestore
- **Authentication:** Firebase Authentication
- **Icons:** Lucide React
- **Development Environment:** Visual Studio Code

## ✨ Key Features

### 1. Student Management
- Add new student records
- View student information
- Manage student details
- Store student academic information

### 2. Subject Management
- Manage subject information
- Organize subjects for academic records

### 3. Marks Management
- Manage student marks by subject
- Maintain academic assessment records

### 4. Merit List Generation
- Display student rankings
- Organize students based on academic performance
- View merit list information

### 5. Dashboard
- Display total student statistics
- View subject statistics
- Monitor academic information
- Access different management sections

### 6. Firebase Integration
- Secure user authentication
- Cloud Firestore database integration
- Persistent storage of student records

## 📂 Project Structure

```text
Merit-List-Management-System/
│
├── src/
│   ├── components/
│   │   └── Dashboard.tsx
│   ├── contexts/
│   ├── types/
│   ├── firebase.ts
│   ├── App.tsx
│   ├── main.tsx
│   └── index.css
│
├── public/
├── package.json
├── package-lock.json
├── vite.config.ts
├── tailwind.config.js
├── tsconfig.json
└── README.md
```

## 🗄️ Database

The application uses Firebase Cloud Firestore.

### Student Collection

Student records include fields such as:

| Field | Description |
|---|---|
| Name | Student name |
| Rollno | Student roll number |
| Aemail | Student email |
| Phone | Contact number |
| Semester | Academic semester |
| batch | Student batch |
| Created_at | Record creation date |
| Updated_at | Last update date |

Additional collections are used by the application for other academic information.

## ⚙️ Installation and Setup

### Prerequisites

- Node.js
- npm
- Visual Studio Code
- Firebase account

### Step 1: Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### Step 2: Navigate to the Project Folder

```bash
cd YOUR_PROJECT_FOLDER
```

### Step 3: Install Dependencies

```bash
npm install
```

### Step 4: Configure Firebase

1. Create a Firebase project.
2. Register a web application.
3. Enable Email/Password Authentication.
4. Create a Cloud Firestore database.
5. Configure your Firebase credentials in `src/firebase.ts`.

Use your own Firebase configuration. Never publish passwords, service account credentials, or private keys.

### Step 5: Run the Application

```bash
npm run dev
```

Open your browser and navigate to:

```text
http://localhost:5173
```

## 📊 Project Objective

The main objective of this project is to develop a simple and efficient student management platform that reduces manual academic record management and makes merit list generation easier.

It demonstrates the practical use of modern frontend technologies, database integration, and authentication in developing a web-based management application.

## 🔮 Future Enhancements

- Student performance analytics
- Advanced search and filtering
- PDF and Excel merit list exports
- Improved role-based access control
- Enhanced academic reporting

## 👨‍💻 Author

**Sanket Kenjale**

Aspiring Data Analyst | Web Development Project

- GitHub: [sanketkenjale0027](https://github.com/sanketkenjale0027)
- LinkedIn: [Sanket Kenjale](https://www.linkedin.com/in/sanket-kenjale-11a182407)

---

*Developed as a student management and academic merit list project using React, TypeScript, and Firebase.*
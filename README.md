# GoatFarm Pro 🐐

A full-stack goat farm management web application designed to simplify farm operations. Manage goat records, breeding activities, pregnancy tracking, vaccination schedules, and farm finances in one place.

Built using **React.js, Node.js, Express.js, and MySQL**.

![React](https://img.shields.io/badge/Frontend-React-61DAFB?logo=react&logoColor=white)
![Node.js](https://img.shields.io/badge/Backend-Node.js-339933?logo=node.js&logoColor=white)
![Express](https://img.shields.io/badge/Framework-Express-000000?logo=express&logoColor=white)
![MySQL](https://img.shields.io/badge/Database-MySQL-4479A1?logo=mysql&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green)

---

## 📌 Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Screenshots](#screenshots)
- [Tech Stack](#tech-stack)
- [Application Pages](#application-pages)
- [Getting Started](#getting-started)
- [Project Structure](#project-structure)
- [Future Improvements](#future-improvements)
- [Contributing](#contributing)
- [License](#license)
- [Author](#author)

## 🚀 Overview

GoatFarm Pro is a full-stack web application developed to help goat farm owners manage their daily farm activities efficiently.

The application provides a centralized platform to maintain goat information, monitor breeding and pregnancy cycles, manage vaccinations, and track income and expenses.

## ✨ Features

- **Goat Management:** Add, view, update, and delete goat records with detailed information.
- **Group Management:** Organize goats into groups and monitor their breeding cycles.
- **Breeding Management:** Record breeding activities and track breeding history.
- **Pregnancy Tracking:** Monitor pregnancy status and related records.
- **Vaccination Management:** Maintain vaccination records and track upcoming vaccinations.
- **Financial Management:** Record farm income and expenses and calculate net profit.
- **Dashboard:** View monthly financial charts, breed distribution, farm statistics, and recently added goats.
- **User Authentication:** User registration and login functionality.

## 📸 Screenshots

Add your project screenshots inside the `screenshots/` folder.

| Dashboard | Goat Management | Finance |
|---|---|---|
| ![Dashboard](screenshots/dashboard.png) | ![Goats](screenshots/goats.png) | ![Finance](screenshots/finance.png) |

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Frontend | React.js |
| Backend | Node.js |
| Framework | Express.js |
| Database | MySQL |
| API | REST API |
| Version Control | Git & GitHub |

## 📄 Application Pages

| Route | Description |
|---|---|
| `/login` | User login and registration |
| `/dashboard` | Farm statistics, charts, and recent activities |
| `/goats` | Add, view, update, and delete goat records |
| `/finance` | Income and expense management |
| `/vaccinations` | Vaccination records and schedules |
| `/settings` | Profile and notification settings |

## ⚙️ Getting Started

Follow these instructions to run the project locally.

### Prerequisites

Install the following software:

- [Node.js](https://nodejs.org/) (v16 or later)
- [MySQL](https://www.mysql.com/) or [XAMPP](https://www.apachefriends.org/)
- [Git](https://git-scm.com/)

### 1. Clone the Repository

```bash
git clone https://github.com/madane-tushar/goat-farm-management.git

cd goat-farm-management
```

### 2. Backend Setup

```bash
cd server

npm install
```

Create the environment configuration file:

```bash
cp .env.example .env
```

For Windows CMD:

```cmd
copy .env.example .env
```

Configure your MySQL database credentials inside `server/.env`.

Example:

```env
DB_HOST=localhost
DB_USER=root
DB_PASSWORD=your_password
DB_NAME=goat_farm
PORT=5000
```

Use the environment variable names expected by your backend code.

### 3. Database Setup

Start MySQL using XAMPP or your installed MySQL server.

Create the database:

```sql
CREATE DATABASE goat_farm;
```

Import the project database schema or SQL file if one is provided.

### 4. Start Backend Server

```bash
node index.js
```

The backend server will start on the configured port.

### 5. Frontend Setup

Open a new terminal and navigate to the project root:

```bash
npm install
```

Start the React application:

```bash
npm start
```

If your project uses Vite, run the script configured in `package.json`, such as:

```bash
npm run dev
```

Open the local URL displayed in your terminal.

For Create React App, the default URL is:

```text
http://localhost:3000
```

## 📁 Project Structure

```text
goat-farm-management/
│
├── public/
│   └── Static files and HTML template
│
├── src/
│   ├── components/
│   ├── pages/
│   ├── assets/
│   └── App.js
│
├── server/
│   ├── routes/
│   ├── controllers/
│   ├── config/
│   ├── index.js
│   └── .env.example
│
├── screenshots/
│
├── package.json
├── README.md
└── LICENSE
```

*Note: This is a suggested high-level structure. Actual folders may differ depending on your implementation.*

## 🔮 Future Improvements

- [ ] Automated testing.
- [ ] SMS and email vaccination reminders.
- [ ] PDF and Excel report generation.
- [ ] Role-based access control for farm staff.
- [ ] Advanced farm analytics and reporting.
- [ ] Mobile responsive improvements.

## 🤝 Contributing

Contributions are welcome!

1. Fork this repository.
2. Create a new feature branch.
3. Make your changes.
4. Commit and push your changes.
5. Submit a Pull Request.

## 📜 License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.

## 👨‍💻 Author

**Tushar Madane**

Full Stack Developer | React.js | Node.js | Express.js | MySQL

- **GitHub:** [@madane-tushar](https://github.com/madane-tushar)
- **LinkedIn:** [Tushar Madane](https://www.linkedin.com/in/tushar-madane-a307a429a)
- **Email:** [Mr.madanetushar@gmail.com](mailto:Mr.madanetushar@gmail.com)

---

⭐ If you like this project, don't forget to give it a star!

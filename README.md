# 🐐 GoatFarm Pro

A full-stack goat farm management application designed to simplify and digitalize day-to-day farm operations. Manage goat records, groups, breeding activities, pregnancy tracking, vaccination schedules, and farm finances in one centralized platform.

**Built With:** React.js, Node.js, Express.js, MySQL, and REST APIs.

---

## 🚀 Project Overview

GoatFarm Pro is a web-based application that helps goat farm owners efficiently manage their farm activities. It provides a centralized dashboard to monitor goat records, breeding history, pregnancy cycles, vaccination schedules, income, and expenses.

The application aims to reduce manual record-keeping and make farm management easier, faster, and more organized.

## ✨ Key Features

- **Goat Management:** Add, view, update, and delete goat records.
- **Group Management:** Organize goats into different groups.
- **Breeding Management:** Record breeding activities and maintain breeding history.
- **Pregnancy Tracking:** Monitor pregnancy status and related records.
- **Vaccination Management:** Maintain vaccination records and upcoming schedules.
- **Financial Management:** Track farm income, expenses, and net profit.
- **Dashboard:** Display farm statistics, monthly financial charts, breed distribution, and recently added goats.
- **User Authentication:** Secure user registration and login.
- **REST API Integration:** Connect frontend and backend through REST APIs.

## 🛠️ Technology Stack

| Layer | Technology |
|---|---|
| Frontend | React.js |
| Backend | Node.js |
| Framework | Express.js |
| Database | MySQL |
| API | REST API |
| Programming Language | JavaScript |
| Version Control | Git & GitHub |

## 📄 Application Modules

| Module / Route | Description |
|---|---|
| `/login` | User login and registration |
| `/dashboard` | Farm statistics, charts, and recent activities |
| `/goats` | Goat record management |
| `/finance` | Income and expense management |
| `/vaccinations` | Vaccination records and schedules |
| `/settings` | Profile and notification settings |

## ⚙️ Installation & Setup

### Prerequisites

Make sure you have installed:

- Node.js (v16 or later)
- MySQL Server or XAMPP
- Git
- npm

### 1. Clone the Repository

```bash
git clone https://github.com/madane-tushar/goat-farm-management.git
```

```bash
cd goat-farm-management
```

### 2. Backend Setup

```bash
cd server
npm install
```

Create a `.env` file in the server folder.

**Windows CMD:**

```cmd
copy .env.example .env
```

**Linux / macOS:**

```bash
cp .env.example .env
```

Configure your database credentials in `server/.env`:

```env
DB_HOST=localhost
DB_USER=root
DB_PASSWORD=your_password
DB_NAME=goat_farm
PORT=5000
```

### 3. Database Setup

1. Start MySQL Server using XAMPP or MySQL Server.
2. Open phpMyAdmin or MySQL Workbench.
3. Create a database:

```sql
CREATE DATABASE goat_farm;
```

4. Import the project's SQL schema if available.

### 4. Start Backend Server

From the `server` directory, execute:

```bash
node index.js
```

Backend server will run on:

```text
http://localhost:5000
```

### 5. Frontend Setup

Open another terminal in the project root directory.

```bash
npm install
```

For Create React App:

```bash
npm start
```

For Vite:

```bash
npm run dev
```

Open the local URL displayed in your terminal.

## 📁 Project Structure

```text
goat-farm-management/
│
├── public/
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
│   ├── .env
│   └── .env.example
│
├── screenshots/
│
├── package.json
├── README.md
└── LICENSE
```

## 📸 Application Screenshots

Add your actual application screenshots inside the `screenshots/` folder.

Example:

```md
![Dashboard](screenshots/dashboard.png)

![Goat Management](screenshots/goat-management.png)

![Finance Management](screenshots/finance.png)

![Vaccination Management](screenshots/vaccinations.png)
```

## 🔮 Future Enhancements

- [ ] Automated testing.
- [ ] SMS and email vaccination reminders.
- [ ] PDF and Excel report generation.
- [ ] Role-based access control for farm staff.
- [ ] Advanced farm analytics and reporting.
- [ ] Improved mobile responsiveness.
- [ ] Automated breeding and vaccination notifications.

## 🤝 Contributing

Contributions are welcome!

1. Fork this repository.
2. Create a new feature branch.
3. Make your changes.
4. Commit and push your changes.
5. Submit a pull request.

## 📜 License

This project is licensed under the MIT License. See the `LICENSE` file for details.

## 👨‍💻 Author

**Tushar Madane**

Full Stack Developer | React.js | Node.js | Express.js | MySQL

- **GitHub:** [@madane-tushar](https://github.com/madane-tushar)
- **LinkedIn:** Tushar Madane
- **Email:** Mr.madanetushar@gmail.com

---

⭐ If you like this project, don't forget to give it a star!

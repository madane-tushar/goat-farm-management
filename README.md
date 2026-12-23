
# 🐐 GoatFarm Pro

A full-stack goat farm management application built to simplify day-to-day farm operations. Manage goat records, groups, breeding activities, pregnancy tracking, vaccination schedules, and farm finances from one place.

**Technology:** React.js, Node.js, Express.js, MySQL, and REST APIs.

## 🚀 Overview

GoatFarm Pro provides a centralized platform for goat farm owners to maintain farm records, monitor breeding and pregnancy cycles, manage vaccination information, and track income and expenses.

## ✨ Features

- **Goat Management:** Create, view, update, and delete goat records.
- **Group Management:** Organize goats into groups and monitor breeding cycles.
- **Breeding Management:** Record breeding activities and maintain breeding history.
- **Pregnancy Tracking:** Track pregnancy status and related records.
- **Vaccination Management:** Maintain vaccination records and track upcoming vaccinations.
- **Financial Management:** Record farm income and expenses and calculate net profit.
- **Dashboard:** View farm statistics, monthly financial charts, breed distribution, and recently added goats.
- **User Authentication:** Register and log in to the application.

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Frontend | React.js |
| Backend | Node.js |
| Framework | Express.js |
| Database | MySQL |
| API | REST API |
| Version Control | Git and GitHub |

## 📄 Application Pages

| Route | Description |
|---|---|
| `/login` | User login and registration |
| `/dashboard` | Farm statistics, charts, and recent activities |
| `/goats` | Goat record management |
| `/finance` | Income and expense management |
| `/vaccinations` | Vaccination records and schedules |
| `/settings` | Profile and notification settings |

## ⚙️ Getting Started

### Prerequisites

- Node.js v16 or later
- MySQL Server or XAMPP
- Git

### 1. Clone Repository

```bash
git clone https://github.com/madane-tushar/goat-farm-management.git
cd goat-farm-management
```

### 2. Backend Setup

```bash
cd server
npm install
```

Create `.env` file:

**Windows CMD**
```cmd
copy .env.example .env
```

**Linux/macOS**
```bash
cp .env.example .env
```

Configure `server/.env`:

```env
DB_HOST=localhost
DB_USER=root
DB_PASSWORD=your_password
DB_NAME=goat_farm
PORT=5000
```

### 3. Database Setup

Start MySQL using XAMPP or MySQL Server.

Create database:

```sql
CREATE DATABASE goat_farm;
```

Import the project's SQL schema if available.

### 4. Start Backend Server

```bash
node index.js
```

### 5. Frontend Setup

Open another terminal in the project root:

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
├── public/
├── src/
│   ├── components/
│   ├── pages/
│   ├── assets/
│   └── App.js
├── server/
│   ├── routes/
│   ├── controllers/
│   ├── config/
│   ├── index.js
│   └── .env.example
├── screenshots/
├── package.json
├── README.md
└── LICENSE
```

## 📸 Screenshots

Add actual application screenshots inside the `screenshots/` folder.

```md
![Dashboard](screenshots/dashboard.png)
![Goat Management](screenshots/goat-management.png)
![Finance](screenshots/finance.png)
```

## 🔮 Future Improvements

- [ ] Automated testing.
- [ ] SMS and email vaccination reminders.
- [ ] PDF and Excel report generation.
- [ ] Role-based access control for farm staff.
- [ ] Advanced farm analytics and reporting.
- [ ] Mobile responsiveness improvements.

## 🤝 Contributing

Contributions are welcome!

1. Fork the repository.
2. Create a feature branch.
3. Make your changes.
4. Commit and push your changes.
5. Submit a pull request.

## 📜 License

This project is licensed under the MIT License. See the `LICENSE` file for details.

## 👨‍💻 Author

**Tushar Madane**

Full Stack Developer | React.js | Node.js | Express.js | MySQL

- GitHub: [@madane-tushar](https://github.com/madane-tushar)
- LinkedIn: Tushar Madane
- Email: Mr.madanetushar@gmail.com

---

⭐ If you like this project, don't forget to give it a star!

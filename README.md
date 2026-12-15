# GoatFarm Pro 🐐

A full-stack goat farm management web app to track goats, breeding, vaccinations, and farm finances in one place. Built with React, Node.js, Express, and MySQL.

![React](https://img.shields.io/badge/Frontend-React-61DAFB?logo=react&logoColor=white)
![Node.js](https://img.shields.io/badge/Backend-Node.js-339933?logo=node.js&logoColor=white)
![Express](https://img.shields.io/badge/Framework-Express-000000?logo=express)
![MySQL](https://img.shields.io/badge/Database-MySQL-4479A1?logo=mysql&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green)

## Table of Contents
- [Features](#features)
- [Screenshots](#screenshots)
- [Tech Stack](#tech-stack)
- [Pages](#pages)
- [Getting Started](#getting-started)
- [Project Structure](#project-structure)
- [Future Improvements](#future-improvements)
- [License](#license)
- [Author](#author)

## Features
- **Goat records:** add, edit, and delete goats with their details
- **Groups and hitting cycle tracking:** organise goats into groups and monitor cycles
- **Breeding and pregnancy management:** record breeding events and track pregnancies
- **Vaccination schedule:** keep track of vaccinations and what is due
- **Finance:** record income and expenses and see net profit
- **Dashboard:** monthly charts, breed distribution, and recent goats
- **Authentication:** login and register

## Screenshots
> Add screenshots in a `screenshots/` folder and link them here.

| Dashboard | Goats | Finance |
|-----------|-------|---------|
| ![Dashboard](screenshots/dashboard.png) | ![Goats](screenshots/goats.png) | ![Finance](screenshots/finance.png) |

## Tech Stack
| Layer     | Technology      |
|-----------|-----------------|
| Frontend  | React           |
| Backend   | Node.js, Express |
| Database  | MySQL           |

## Pages
| Route           | Description                          |
|-----------------|--------------------------------------|
| `/login`        | Login and register                   |
| `/dashboard`    | Stats, charts, recent goats          |
| `/goats`        | Add, edit, delete goats              |
| `/finance`      | Income and expense tracking          |
| `/vaccinations` | Vaccination tracker                  |
| `/settings`     | Profile and notification settings    |

## Getting Started

### Prerequisites
- [Node.js](https://nodejs.org/) (v16 or later)
- MySQL (for example via [XAMPP](https://www.apachefriends.org/))
- Git

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/madane-tushar/goat-farm-management.git
   cd goat-farm-management
   ```

2. **Set up the backend**
   ```bash
   cd server
   npm install
   cp .env.example .env
   ```
   Open `server/.env` and fill in your MySQL credentials (host, user, password, database name).

3. **Set up the database**
   Start MySQL and create the database you named in `.env`:
   ```sql
   CREATE DATABASE goat_farm;
   ```

4. **Run the server**
   ```bash
   node index.js
   ```

5. **Run the frontend** (in a new terminal, from the project root)
   ```bash
   npm install
   npm start
   ```

The app runs at **http://localhost:3000**.

## Project Structure
```
goat-farm-management/
├── public/    # Static files and HTML template
├── src/       # React frontend (pages, components)
└── server/    # Node.js + Express backend, MySQL connection
```

## Future Improvements
- [ ] Automated tests
- [ ] SMS or email reminders for vaccinations
- [ ] Data export to PDF and Excel

## Contributing
Contributions are welcome. Fork the repo, create a feature branch, and open a pull request.

## License
This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.

## Author
**Tushar Madane**
- GitHub: [@madane-tushar](https://github.com/madane-tushar)
- LinkedIn: [Tushar Madane](https://www.linkedin.com/in/tushar-madane-a307a429a)
- Email: Mr.madanetushar@gmail.com

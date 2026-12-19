# Student Management System

A web-based Student Management System designed to simplify and organize the daily administrative and academic activities of educational institutions. The application provides a centralized platform to manage student information, admissions, attendance, payments, examinations, results, notices, and institutional reports.

The system includes an interactive dashboard and administrative features to help institutions manage their operations efficiently.

This repository is maintained by **Anuradha Pradhan**.

If you find a bug or have suggestions for improvements, feel free to open an issue or submit a pull request.

## Table of Contents

- [Features](#features)
- [Technology Stack](#technology-stack)
- [Screenshots](#screenshots)
- [Installation](#installation)
- [Project Structure](#project-structure)
- [Author](#author)

## Features

### Student Management
- Add and manage student information.
- Maintain student profiles and records.
- Admit students into multiple programs.
- Manage student programs and batches.

### Attendance Management
- Record student attendance.
- Manage attendance by program, batch, and date.
- Generate monthly attendance reports.
- View attendance information and records.

### Payment Management
- Manage student payments and payment records.
- Track payment status.
- Manage institutional income and expenses.
- Generate payment and financial reports.

### Examination and Result Management
- Create and manage examinations.
- Organize examination categories and subjects.
- Add and manage examination results.
- Generate student result information and rankings.
- Provide public result viewing functionality.

### ID Card Management
- Generate student identification cards.
- Customize ID card layouts.
- Manage ID card information.
- Print student ID cards.

### Notice and Communication
- Create and manage institutional notices.
- Send notifications through the available SMS functionality.
- Manage communication and notice records.
- Includes an internal chat feature.

### Dashboard and Reports
- Interactive administrative dashboard.
- Display student and notice information.
- View attendance, payment, income, and expense reports.
- Monitor institutional activities.
- Maintain records of user activities and changes.

## Technology Stack

The project uses the following technologies and tools:

| Technology | Purpose |
|---|---|
| PHP | Backend development and server-side logic |
| MySQL | Database management |
| JavaScript | Frontend functionality and interactions |
| AJAX | Asynchronous requests |
| HTML5 | Web page structure |
| CSS3 | Styling and layout |
| Bootstrap | Responsive user interface |
| jQuery | DOM manipulation and event handling |
| DataTables | Interactive data tables |
| Font Awesome | Icons and interface elements |
| Google Charts | Dashboard visualizations |

## Screenshots

The following screenshots provide an overview of the application's interface and major modules.

### Login and Dashboard

![Login Screen](https://raw.githubusercontent.com/Anuradha011/StudentManagementSystem/main/screen_shot/login_screen.png)

![Dashboard](https://raw.githubusercontent.com/Anuradha011/StudentManagementSystem/main/screen_shot/dashboard.PNG)

### User and Student Management

![User Profile](https://raw.githubusercontent.com/Anuradha011/StudentManagementSystem/main/screen_shot/user_profile.PNG)

![Student Profile](https://raw.githubusercontent.com/Anuradha011/StudentManagementSystem/main/screen_shot/student_profile.PNG)

### Student ID Card

![Student ID Card](https://raw.githubusercontent.com/Anuradha011/StudentManagementSystem/main/screen_shot/id_card.PNG)

![Print ID Card](https://raw.githubusercontent.com/Anuradha011/StudentManagementSystem/main/screen_shot/print_id_card.PNG)

### Attendance Management

![Monthly Attendance Report](https://raw.githubusercontent.com/Anuradha011/StudentManagementSystem/main/screen_shot/monthly_attendence_report.PNG)

### Payment Management

![Payment Dashboard](https://raw.githubusercontent.com/Anuradha011/StudentManagementSystem/main/screen_shot/payment_dashboard.PNG)

![Payment Status List](https://raw.githubusercontent.com/Anuradha011/StudentManagementSystem/main/screen_shot/payment_status_list.PNG)

![Payment Receipt](https://raw.githubusercontent.com/Anuradha011/StudentManagementSystem/main/screen_shot/payment_money_recept.PNG)

### Communication and Activity Tracking

![SMS Dashboard](https://raw.githubusercontent.com/Anuradha011/StudentManagementSystem/main/screen_shot/sms_dashboard.PNG)

![User Activity Comparison](https://raw.githubusercontent.com/Anuradha011/StudentManagementSystem/main/screen_shot/compare_user_activity_data.PNG)

### Customization and Settings

![Multiple Themes](https://raw.githubusercontent.com/Anuradha011/StudentManagementSystem/main/screen_shot/theme_change.PNG)

![Institute Settings](https://raw.githubusercontent.com/Anuradha011/StudentManagementSystem/main/screen_shot/update_setting.png)

## Installation

Follow these steps to set up the project locally.

### Prerequisites

Make sure you have the following installed:

- PHP
- MySQL
- Apache Server
- XAMPP, WAMP, or another local PHP development environment
- Web browser

### Step 1: Clone the Repository

```bash
git clone https://github.com/Anuradha011/StudentManagementSystem.git
```

### Step 2: Move the Project

If you are using XAMPP, move the cloned project folder into:

```text
C:\xampp\htdocs\
```

### Step 3: Start the Local Server

Open XAMPP Control Panel and start:

- Apache
- MySQL

### Step 4: Configure the Database

Create a MySQL database and configure the database connection according to the project's configuration files.

The repository includes SQL files under the `sql/` directory:

```text
sql/
├── install_sql.sql
└── sql.sql
```

Use the database setup process provided by the application and ensure that your database connection details are configured correctly.

### Step 5: Open the Application

Open your browser and navigate to:

```text
http://localhost/StudentManagementSystem/
```

Follow the installation process displayed by the application, if required.

Once the setup is complete, access the login page and sign in using the credentials configured during installation.

## Project Structure

```text
StudentManagementSystem/
│
├── config/              # Database and application configuration
├── layout/              # Common layouts and interface components
├── page/                # Application modules and page interfaces
│   ├── account/
│   ├── attend/
│   ├── exam/
│   ├── id_card/
│   ├── index/
│   ├── notice/
│   ├── payment/
│   ├── program/
│   ├── report/
│   └── result/
│
├── script/              # Backend application logic
├── sql/                 # Database SQL files
├── screen_shot/         # Application screenshots
├── student/             # Supporting application resources
├── style/               # CSS, JavaScript, and UI resources
├── tool/                # Supporting libraries and utilities
│
├── index.php            # Application entry point
├── login.php            # Login page
├── install_system.php   # Installation entry point
└── README.md
```

## Author

**Anuradha Pradhan**

GitHub: [@Anuradha011](https://github.com/Anuradha011)

Project Repository: [Student Management System](https://github.com/Anuradha011/StudentManagementSystem)

---

If you have suggestions, improvements, or encounter any issues, feel free to contribute through GitHub Issues or Pull Requests.

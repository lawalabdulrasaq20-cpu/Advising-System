🎓 Student Advising System

![PHP](https://img.shields.io/badge/PHP-8.0-blue)
![MySQL](https://img.shields.io/badge/MySQL-Database-orange)
![Tailwind CSS](https://img.shields.io/badge/TailwindCSS-UI-38B2AC)
![License](https://img.shields.io/badge/License-MIT-green)

A **web-based Student Advising System** built with **PHP, MySQL, and Tailwind CSS** to manage students, advisors, courses, and advising sessions efficiently.

---

## ✨ Features

### 👩‍🎓 Students

* Add, view, edit, and manage students
* Track student details and enrollment year

### 🧑‍🏫 Advisors

* Manage advisors
* Assign advisors to advising sessions

### 📚 Courses

* Create and manage courses
* View all available courses

### 🗓️ Advising Sessions

* Create advising sessions
* View recent and past sessions
* Track session status (Completed / Follow-up Required)

### 🔐 Authentication

* Secure login system
* Session-based authentication
* Role-ready structure (Admin / Advisor)

### 📊 Dashboard

* Overview statistics:

  * Total Students
  * Total Advisors
  * Total Courses
  * Total Sessions
* Recent students and advising sessions

---

## 🛠️ Tech Stack

| Layer    | Technology                 |
| -------- | -------------------------- |
| Frontend | Tailwind CSS, Font Awesome |
| Backend  | PHP                        |
| Database | MySQL                      |
| Server   | Apache (XAMPP)      |

---

## ⚙️ Installation & Setup

### 1️⃣ Clone the repository

```bash
[git clone https://github.com/lawalabdulrasaq20-cpu/Advising-System.git]
```

### 2️⃣ Move project to server directory

```text
htdocs/student-advising-system
```

### 3️⃣ Create the database

* Open **phpMyAdmin**
* Create a database named:

```sql
student_advising_system
```

### 4️⃣ Import database

* Import the provided `.sql` file into the database

### 5️⃣ Configure database connection

Edit:

```php
config/database.php
```

Update credentials:

```php
$host = "localhost";
$dbname = "student_advising_system";
$username = "root";
$password = "";
```

### 6️⃣ Run the project

Open your browser:

```text
http://localhost/student-advising-system
```

---

## 🔑 Default Login (Example)

```text
Email: admin@example.com
Password: password123
```

*(Change credentials after first login)*

---

## 🚀 Future Improvements

* Role-based access control
* Search & filtering
* Email notifications
* Reporting & analytics
* Responsive mobile optimizations

---

## 📜 License

This project is licensed under the **MIT License**.

You are free to use, modify, and distribute this project for learning and development purposes.

---

## 👨‍💻 Author

** Name lawal Abdulrasaq**
Student / Developer

If you like this project, ⭐ star the repository on GitHub!
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/13e3fd60-045b-4a57-b2c0-9be26d5162bb" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/9671615d-bc3a-411f-95bf-262d66516246" />



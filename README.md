# ProjetWeb E-Learning

A web-based E-Learning platform built with **PHP** and **MySQL**, following the **MVC (Model-View-Controller)** architecture. This project provides a complete online learning environment with course management, quizzes, exams, forums, payments, and support ticketing.

## Features

- **User Management** -- Registration, login, role-based access (Admin/User), and user search
- **Course Management** -- Create, update, delete, and browse courses with categories, difficulty levels, pricing, and scheduling
- **Quizzes & Questions** -- Build quizzes with multiple-choice questions and answer options
- **Exams** -- Schedule and manage exams linked to courses with date and duration tracking
- **Course Resumes** -- Summaries authored by students or instructors, linked to specific courses
- **Discussion Forum** -- Create forum topics by type, post messages with like/dislike functionality
- **Payments & Transactions** -- Process payments via card and track course purchase transactions
- **Support Tickets** -- Submit and manage support tickets with priority levels and status tracking
- **Interventions** -- Track and manage intervention actions on support tickets
- **Dark Mode** -- Toggle between light and dark themes across the UI

## Tech Stack

| Layer      | Technology              |
|------------|-------------------------|
| Backend    | PHP (OOP)               |
| Database   | MySQL (via PDO)         |
| Frontend   | HTML, CSS, Bootstrap 5  |
| Architecture | MVC Pattern           |

## Project Structure

```
ProjetWeb_E_Learning/
|
|-- Model/                  # Data models (PHP classes)
|   |-- User.php            # User model (id, name, email, password, roles)
|   |-- cours.php           # Course model (title, dates, difficulty, category, price)
|   |-- Quiz.php            # Quiz model (id, title)
|   |-- Questions.php       # Question model (linked to quiz)
|   |-- Question_opt.php    # Question options model (answer choices)
|   |-- examen.php          # Exam model (linked to course, date, duration)
|   |-- resumes.php         # Resume/summary model (linked to course)
|   |-- forum.php           # Forum topic model (subject, description, type)
|   |-- message.php         # Forum message model (content, likes/dislikes)
|   |-- payement.php        # Payment model (card details)
|   |-- transaction.php     # Transaction model (course, amount, date)
|   |-- crud.php            # Support ticket model
|   |-- intermodel.php      # Intervention model
|
|-- Controller/             # Business logic & database operations
|   |-- UserC.php           # User CRUD, login, search, role management
|   |-- coursC.php          # Course CRUD with sorting
|   |-- QuizC.php           # Quiz CRUD with pagination
|   |-- QuestionC.php       # Question CRUD
|   |-- Question_optC.php   # Question option CRUD
|   |-- examenC.php         # Exam CRUD
|   |-- resumeC.php         # Resume CRUD
|   |-- forumC.php          # Forum CRUD with type filtering
|   |-- messageC.php        # Message CRUD with like/dislike
|   |-- payementc.php       # Payment CRUD
|   |-- transactionc.php    # Transaction CRUD
|   |-- tache.php           # Ticket CRUD with status filtering
|   |-- inter.php           # Intervention CRUD
|
|-- View/                   # Frontend pages (HTML/PHP)
|
|-- config.php              # Database connection configuration
|-- styles.css              # Bootstrap 5 + custom styles
|-- index.css               # Additional custom styles (dark mode, navigation, forms)
```

## Prerequisites

- **PHP** >= 7.4
- **MySQL** >= 5.7
- A local web server such as **XAMPP**, **WAMP**, or **MAMP**

## Installation

1. **Clone the repository**

   ```bash
   git clone https://github.com/farahbenchikha/ProjetWeb_E_Learning.git
   ```

2. **Set up the web server**

   Copy or move the project folder into your web server's root directory:
   - **XAMPP**: `htdocs/`
   - **WAMP**: `www/`
   - **MAMP**: `htdocs/`

3. **Create the database**

   - Open **phpMyAdmin** (usually at `http://localhost/phpmyadmin`)
   - Create a new database for the project
   - Import the SQL schema if provided, or create the required tables based on the models

4. **Configure the database connection**

   Update `config.php` with your database credentials:

   ```php
   $host = 'localhost';
   $dbname = 'your_database_name';
   $username = 'root';
   $password = '';
   ```

5. **Access the application**

   Open your browser and navigate to:

   ```
   http://localhost/ProjetWeb_E_Learning/
   ```

## Database Tables

The application uses the following database tables:

| Table           | Description                              |
|-----------------|------------------------------------------|
| `user`          | User accounts and roles                  |
| `cours`         | Courses with scheduling and pricing      |
| `quiz`          | Quiz definitions                         |
| `questions`     | Quiz questions                           |
| `question_opt`  | Multiple-choice answer options           |
| `examen`        | Exams linked to courses                  |
| `resumes`       | Course summaries by students/instructors |
| `forum`         | Discussion forum topics                  |
| `message`       | Forum messages with reactions            |
| `payment`       | Payment card information                 |
| `transaction`   | Course purchase transactions             |
| `ticket_inter`  | Support tickets                          |
| `interract`     | Interventions on tickets                 |

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/my-feature`)
3. Commit your changes (`git commit -m 'Add my feature'`)
4. Push to the branch (`git push origin feature/my-feature`)
5. Open a Pull Request

## License

This project is developed as part of an academic curriculum at [ESPRIT](https://esprit.tn/).

PawMatch is a pet adoption platform designed to enable users to browse pets, apply for adoption, and manage the adoption process. The project is built using HTML, CSS, Bootstrap for the frontend, and Node.js with Express for the backend. MySQL is used for storing user data, pet listings, and adoption applications.

# Project Stack

* Frontend: HTML, CSS, Bootstrap
* Backend: Node.js, Express
* Database: MySQL (for storing users, pets, and adoption data)
* File Sharing: The project is hosted on GitHub and can be cloned for local setup link https://github.com/harmanpreet09/409-capestone-project.

# How to Set Up the Project Locally

The PawMatch Project is available on GitHub. To set it up locally, follow the steps below.

### Prerequisites

* Node.js installed on your machine
* MAMP (Macintosh, Apache, MySQL, PHP) installed for MySQL database management
* A GitHub account and the ability to clone repositories

# Steps to Set Up Locally

* Clone the Repository
Navigate to the GitHub repository link:
Clone the repository to your local system using the following command in your terminal or command prompt:

* Navigate to the Project Directory
Open a terminal or command prompt and navigate to the project folder

* Install Node.js Dependencies
Install the necessary Node.js dependencies (like Express, mysql2, etc.) using the following command:
```
npm install

```

# Set Up the MySQL Database with MAMP
Install and Configure MAMP:

Download and install MAMP from MAMP Official Website.
Open MAMP and start the MySQL server.
Note the port number (default: 3306) and root user credentials (root for both username and password).


# Using MySQL (Direct Installation)
Install MySQL:

* Download and install MySQL Server from [MySQL Community Downloads](https://dev.mysql.com/downloads/).
* Ensure the MySQL service is running on your system.
* Create the Database:
* Open MySQL Workbench or use the MySQL CLI.
* Create a new database named pawmatch by running the following SQL command

```
CREATE

DATABASE

pawmatch; 

```

# Import the Database Tables:

* Locate the /db folder in the project directory, which contains the SQL files required for the database schema and data.

# Set Up Environment Variables
In the 409-capestone-project folder, there is a .env file containing placeholders for MySQL credentials. Open the file and configure it with your MySQL setup:

```
DB_HOST=localhost

DB_USER=root

DB_PASSWORD=root

DB_NAME=pawmatch

```
# Start the Node.js Backend
After setting up the database and environment variables, start the Node.js backend by running

```
npm start

```

# Open your browser and navigate to:

```
http://localhost:4000

```
You should now be able to interact with the PawMatch platform locally. The homepage will load, and you can begin browsing pets, signing up, logging in, and submitting adoption applications.

# Project Folder Structure
```
├── db/
├── node_modules/
├── public/
│   ├── images/
│   ├── browsepage.html
│   ├── browsepet.js
│   ├── checkstatus.js
│   ├── contact.js
│   ├── contactus.html
│   ├── custom form.js
│   ├── home.html
│   ├── how-to.html
│   ├── index.html
│   ├── login.html
│   ├── login.js
│   ├── petadvice.html
│   ├── signup.html
│   ├── signup.js
│   ├── status.html
│   └── style.css
├── .env
├── .gitignore
├── package-lock.json
├── package.json
├── README.md
└── server.js
```

# Backend

* Server File (server.js)
* The server.js file contains the following key components

### API Routes:

* Handles user registration, login, pet browsing, and adoption requests.
### Controllers and Logic:

* User Management: Processes user signup, login, and session handling.
* Pet Management: Fetches pet data from the MySQL database and applies search filters (e.g., breed, size, and age).
* Adoption Requests: Manages the submission of adoption requests and stores them in the adoption_requests table.
### Database Interaction:

* Contains SQL queries to interact with the users, pets, and adoption_requests tables, including inserting, updating, and retrieving data from MySQL.

# Database Schema

The PawMatch platform uses a MySQL database to store information about users, pets, and adoption requests. Below is an overview of the table structure. Also database files are in db folder

### users Table:
```
CREATE TABLE users (
    id INT AUTO_INCREMENT PRIMARY KEY,
    username VARCHAR(255) NOT NULL,
    email VARCHAR(255) NOT NULL,
    password VARCHAR(255) NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

```

### pets Table:


```
CREATE TABLE pets (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(255) NOT NULL,
    breed VARCHAR(255),
    size ENUM('small', 'medium', 'large'),
    age INT,
    image_url VARCHAR(255),
    available BOOLEAN DEFAULT TRUE
);

```
### adoption_requests Table:
```
CREATE TABLE adoption_requests (
    id INT AUTO_INCREMENT PRIMARY KEY,
    user_id INT,
    pet_id INT,
    status ENUM('Pending', 'Under Process', 'Completed'),
    request_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES users(id),
    FOREIGN KEY (pet_id) REFERENCES pets(id)
);

```

Sharing the Project
The PawMatch Project is hosted on GitHub and can be cloned using the repository link provided. Follow the steps in the setup guide above to run the project locally.


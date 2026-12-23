
🚀 Full Stack Development – Installation and Setup Guide

This document explains the step-by-step installation and configuration of the tools and technologies required for Full Stack Web Development.

📌 Table of Contents
System Requirements
Install Visual Studio Code
Install Google Chrome
Install Node.js and npm
Install Git
Install GitHub
Install MongoDB
Install MongoDB Compass
Install Postman
Install React.js
Install Express.js
Install Required VS Code Extensions
Create a Full Stack Project
Run the Application
Verify the Installation
Common Installation Issues
1. System Requirements

Before starting the installation, ensure your system meets the following requirements.

Requirement	Recommended
Operating System	Windows 10/11, Linux, macOS
RAM	8 GB or above
Processor	Intel i5 or equivalent
Storage	10 GB free space
Internet	Stable internet connection
2. Install Visual Studio Code

Visual Studio Code is a source code editor used to write and manage application code.

Installation Steps
Visit the official website: https://code.visualstudio.com/
Download Visual Studio Code for your operating system.
Run the installer.
Accept the license agreement.
Select the required installation options.
Complete the installation.
Open Visual Studio Code.
Verify Installation

Open the terminal and execute:

bash
code --version

3. Install Google Chrome

Google Chrome is a web browser used to run and test web applications.

Installation Steps
Visit https://www.google.com/chrome/
Download Google Chrome.
Run the installer.
Complete the installation.
Open Google Chrome.
Developer Tools

Press:

text
F12


Developer Tools provide:

Console
Elements Inspector
Network Monitoring
Application Storage
Performance Monitoring
4. Install Node.js and npm

Node.js is a JavaScript runtime environment used for backend development.

npm (Node Package Manager) is used to install and manage JavaScript packages.

Installation Steps
Visit the official website: https://nodejs.org/
Download the latest LTS version.
Run the installer.
Accept the license agreement.
Keep the default installation options.
Complete the installation.
Restart the terminal.
Verify Installation
bash
node -v
npm -v


Both commands should display installed version numbers.

What is npm?

npm is used to:

Install packages.
Manage dependencies.
Run project scripts.
Update packages.
Important npm Commands
bash
npm init -y
npm install
npm install package-name
npm uninstall package-name
npm update

5. Install Git

Git is a version control system used to track changes in source code.

Installation Steps
Visit https://git-scm.com/
Download Git for your operating system.
Run the installer.
Select the default configuration options unless you need custom settings.
Complete the installation.
Verify Installation
bash
git --version

Configure Git

Set your username:

bash
git config --global user.name "Your Name"


Set your email:

bash
git config --global user.email "your-email@example.com"

Important Git Commands
bash
git init
git status
git add .
git commit -m "Initial commit"
git branch
git push
git pull

6. Install GitHub Access

GitHub is an online platform used to host Git repositories and collaborate on projects.

Setup Steps
Visit https://github.com/
Create a GitHub account.
Verify your email address.
Log in to GitHub.
Create a new repository.
Copy the repository URL.
Connect a Local Project to GitHub
bash
git init

git add .

git commit -m "Initial commit"

git branch -M main

git remote add origin YOUR_REPOSITORY_URL

git push -u origin main


Replace YOUR_REPOSITORY_URL with your actual repository URL.

7. Install MongoDB

MongoDB is a NoSQL database used to store application data in document format.

Installation Steps
Visit https://www.mongodb.com/try/download/community
Select your operating system.
Select the MongoDB Community Server version.
Download the installer.
Run the installer.
Select Complete Installation.
Configure MongoDB as a service.
Finish the installation.
Verify Installation

If MongoDB Shell (mongosh) is installed and available in PATH:

bash
mongosh --version


Connect to the local MongoDB server:

bash
mongosh


Default local connection string:

text
mongodb://127.0.0.1:27017

8. Install MongoDB Compass

MongoDB Compass is a graphical user interface used to manage MongoDB databases.

Installation Steps
Visit https://www.mongodb.com/products/tools/compass
Download MongoDB Compass.
Run the installer.
Complete the installation.
Open MongoDB Compass.
Connect to MongoDB

Enter the following connection string:

text
mongodb://127.0.0.1:27017


Click Connect.

You can now:

Create databases.
Create collections.
Insert documents.
View records.
Update documents.
Delete documents.
9. Install Postman

Postman is an API development and testing platform used to send HTTP requests and inspect responses.

Installation Steps
Visit https://www.postman.com/downloads/
Download Postman.
Run the installer.
Complete the installation.
Open Postman.
Test an API

Example URL:

text
https://jsonplaceholder.typicode.com/users


Steps:

Open Postman.
Select GET method.
Enter the URL.
Click Send.
View the JSON response.
HTTP Methods
Method	Purpose
GET	Retrieve data
POST	Create data
PUT	Replace data
PATCH	Update data
DELETE	Delete data
10. Install React.js

React is a JavaScript library used to build interactive user interfaces.

React projects can be created using Vite.

Installation Steps

First, ensure Node.js and npm are installed.

Open the terminal and execute:

bash
npm create vite@latest my-frontend -- --template react


Navigate to the project directory:

bash
cd my-frontend


Install dependencies:

bash
npm install


Start the development server:

bash
npm run dev


Open the local URL displayed in the terminal.

Usually:

text
http://localhost:5173

React Project Structure
text
my-frontend/
│
├── node_modules/
├── public/
├── src/
│   ├── assets/
│   ├── App.jsx
│   ├── App.css
│   ├── index.css
│   └── main.jsx
│
├── index.html
├── package.json
└── vite.config.js

11. Install Express.js

Express.js is a Node.js framework used to develop backend applications and REST APIs.

Step 1: Create Backend Folder
bash
mkdir backend
cd backend

Step 2: Initialize Node.js Project
bash
npm init -y

Step 3: Install Express
bash
npm install express

Step 4: Install Nodemon

Nodemon automatically restarts the server when code changes.

bash
npm install --save-dev nodemon

Step 5: Create server.js
javascript
const express = require("express");

const app = express();

app.use(express.json());

app.get("/", (req, res) => {
    res.send("Backend Server Running Successfully");
});

app.listen(3000, () => {
    console.log("Server running on port 3000");
});

Step 6: Run the Server
bash
node server.js


Or use Nodemon:

bash
npx nodemon server.js

Test the Server

Open your browser:

text
http://localhost:3000


Expected response:

text
Backend Server Running Successfully

12. Install Required VS Code Extensions

The following extensions are useful for full stack development.

Extension	Purpose
Prettier	Code formatting
ESLint	JavaScript code quality
Live Server	Run static HTML pages
ES7+ React Snippets	React code snippets
Auto Rename Tag	Automatically rename HTML tags
Path Intellisense	File path suggestions
GitLens	Git integration
MongoDB for VS Code	MongoDB integration
Installation Steps
Open Visual Studio Code.
Click Extensions.
Search for the extension.
Select the required extension.
Click Install.

Shortcut:

text
Ctrl + Shift + X

13. Create a Complete Full Stack Project

Now create a basic project structure containing frontend and backend applications.

Project Structure
text
full-stack-project/
│
├── frontend/
│   ├── src/
│   ├── public/
│   └── package.json
│
├── backend/
│   ├── server.js
│   ├── package.json
│   └── node_modules/
│
└── README.md

Create Root Folder
bash
mkdir full-stack-project
cd full-stack-project

Create Frontend
bash
npm create vite@latest frontend -- --template react

cd frontend

npm install

Create Backend

Open another terminal in the root project directory.

bash
mkdir backend

cd backend

npm init -y

npm install express mongoose cors dotenv

npm install --save-dev nodemon

Backend Packages
Package	Purpose
express	Backend framework
mongoose	MongoDB object modeling
cors	Cross-origin resource sharing
dotenv	Environment variable management
nodemon	Automatic server restart
14. Connect Backend to MongoDB

Create a file named server.js inside the backend folder.

javascript
const express = require("express");
const mongoose = require("mongoose");
const cors = require("cors");
require("dotenv").config();

const app = express();

app.use(express.json());
app.use(cors());

mongoose.connect(process.env.MONGO_URI)
    .then(() => console.log("MongoDB Connected"))
    .catch((error) => console.error(error));

app.get("/", (req, res) => {
    res.send("Full Stack Backend is Running");
});

const PORT = process.env.PORT || 3000;

app.listen(PORT, () => {
    console.log(`Server running on port ${PORT}`);
});


Create a .env file inside the backend folder:

env
PORT=3000
MONGO_URI=mongodb://127.0.0.1:27017/fullstackdb


Do not upload .env files containing credentials or secrets to GitHub.

Add .env to .gitignore.

15. Run the Complete Application
Start Backend

Open a terminal:

bash
cd backend

npx nodemon server.js


Backend URL:

text
http://localhost:3000

Start Frontend

Open another terminal:

bash
cd frontend

npm run dev


Frontend URL:

text
http://localhost:5173

Application Communication
text
       REACT FRONTEND
       localhost:5173
              |
              |
          HTTP API
              |
              |
       EXPRESS BACKEND
       localhost:3000
              |
              |
          MONGODB
       localhost:27017

16. Verify the Installation

Use the following commands to verify that the required tools are installed.

Technology	Verification Command
VS Code	code --version
Node.js	node -v
npm	npm -v
Git	git --version
MongoDB Shell	mongosh --version
React	npm list react
Express	npm list express
Installation Checklist
Install Visual Studio Code
Install Google Chrome
Install Node.js
Verify npm installation
Install Git
Configure Git username and email
Create GitHub account
Install MongoDB Community Server
Install MongoDB Compass
Install Postman
Create React application
Install Express.js
Install VS Code extensions
Create frontend project
Create backend project
Connect backend with MongoDB
Run frontend and backend successfully
17. Common Installation Issues
Issue 1: Node Command Not Recognized

Problem:

text
'node' is not recognized as an internal or external command


Solution:

Check whether Node.js is installed.
Verify the Node.js installation path is included in PATH.
Restart the terminal.
Reinstall Node.js if necessary.
Issue 2: npm Command Not Recognized

Solution:

Verify Node.js installation.
Check npm installation.
Restart the terminal.
Check environment variables.
Issue 3: MongoDB Connection Failed

Solution:

Ensure MongoDB Community Server is installed.
Check whether the MongoDB service is running.
Verify the connection string.
Check the default MongoDB port.
Issue 4: Port Already in Use

Problem:

text
Error: listen EADDRINUSE


Solution:

Check whether another application is using the port.
Stop the existing process or configure another available port.
🎯 Final Objective

After completing this installation guide, the development environment should be ready for building full stack web applications.

The installed tools will help in:

Writing frontend code.
Developing backend applications.
Managing databases.
Creating and testing APIs.
Tracking code changes using Git.
Hosting repositories on GitHub.
Building and deploying complete web applications.

Happy Coding! Keep Learning and Keep Building! 🚀

📚 Official Installation Links
Tool	Official Website
VS Code	https://code.visualstudio.com/
Google Chrome	https://www.google.com/chrome/
Node.js	https://nodejs.org/
Git	https://git-scm.com/
GitHub	https://github.com/
MongoDB	https://www.mongodb.com/
MongoDB Compass	https://www.mongodb.com/products/tools/compass
Postman	https://www.postman.com/
React	https://react.dev/
Express.js	https://expressjs.com/
Vite	https://vite.dev/

# Support Ticket Management API

This is a backend REST API for a company helpdesk system. It allows users to create tickets, support staff to manage them, and managers to oversee the system and assign roles. 

Built with Node.js, Express, and SQLite.

## Features Included
* JWT Authentication & bcrypt password hashing
* Role-Based Access Control (MANAGER, SUPPORT, USER)
* Ticket lifecycle enforcement (OPEN → IN_PROGRESS → RESOLVED → CLOSED)

## Setup and Run Instructions

**1. Install dependencies**
Make sure you have Node.js installed. Open your terminal in the project folder and run:
npm install

**2. Setup Environment Variables**
Create a `.env` file in the main folder and add your secret key:
PORT=3000
JWT_SECRET=your_secret_key_here

**3. Seed the Database (Important First Step)**
Because the API uses strict Role-Based Access Control, you need an initial `MANAGER` account to create other users. Run the seed script to automatically create the database, populate the required roles, and create a default admin account:
node seed.js

*Default Manager Credentials created by the seed file:*
* **Email:** admin@helpdesk.com
* **Password:** admin123

**4. Start the server**
Run the following command to start the API:
node index.js

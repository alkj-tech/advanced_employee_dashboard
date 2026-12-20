# Employee Dashboard

## Overview

This application is a simple employee management dashboard designed to help a business view, add, update, and remove employee records from a central system. It is a lightweight full-stack app that demonstrates how a modern web application can connect a user interface to a backend API and a database.

## Business Purpose

The app supports everyday HR and operations tasks such as:

- Keeping a list of employees in one place
- Viewing key employee details like name, position, salary, and age
- Creating new employee records
- Editing existing employee information
- Removing employees from the directory

In a real business setting, this kind of app can help teams maintain a basic workforce directory and support employee administration workflows.

## Tech Stack (Top to Bottom)

### 1. Frontend

- HTML for the page structure
- CSS for styling and layout
- Bootstrap for responsive UI components and styling
- Vanilla JavaScript for dynamic behavior
- Fetch API to call the backend service

### 2. Backend

- Node.js as the runtime environment
- Express.js as the web server and API framework
- CORS enabled to allow frontend requests from the local development environment

### 3. Database

- MongoDB as the data storage layer
- Mongoose-style document storage is handled through the MongoDB Node.js driver

## Application Flow

1. The user opens the dashboard in the browser.
2. The frontend loads employee data from the backend API.
3. The backend receives the request and queries the MongoDB database.
4. The database returns employee records to the backend.
5. The backend sends the data back to the frontend.
6. The frontend updates the table and summary cards on the screen.

## Request Flow Example

### Read employees

- Browser calls: GET /api/employees/get
- Backend route handles the request
- Database returns all employee documents
- Frontend displays them in the table

### Create employee

- Browser submits employee form data
- Frontend sends POST /api/employees
- Backend builds a new employee document
- Database stores the record
- Frontend refreshes the employee list

### Update/Delete employee

- Browser sends PUT or DELETE requests with the employee ID
- Backend locates the matching record in MongoDB
- The database updates or removes the record
- Frontend reloads the current data

## Project Structure

- frontend/: user interface files
  - index.html: main dashboard page
  - app.js: frontend logic for fetching and rendering data
- backend/: server and API code
  - server.js: Express entry point
  - api/employees.js: CRUD routes for employees
  - db/index.js: MongoDB connection logic

## Local Setup

### Prerequisites

- Node.js installed
- MongoDB running locally on port 27017

### Run the app

1. Start the backend server:

   ```bash
   cd backend
   npm install
   npm start
   ```

2. Open the frontend in a browser. If using a simple static server, open the frontend folder or use a local file server.

## Notes

This project is intentionally simple and focused on demonstrating the core architecture of a full-stack web app:

- UI
- API layer
- Database persistence
- CRUD operations

It can be expanded later with authentication, search, pagination, reporting, and a richer employee profile experience.

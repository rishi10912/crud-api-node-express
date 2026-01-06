# CRUD REST API with Node.js and Express

## Overview
This project is a simple **CRUD (Create, Read, Update, Delete) REST API** built using **Node.js** and **Express.js**.  

The API exposes endpoints to create, retrieve, update, and delete user records using HTTP methods and JSON payloads.

This project serves as a **foundational backend exercise** and will be incrementally enhanced with production-grade features in future iterations.

---

## Technologies Used
- **Node.js** (ES Modules)
- **Express.js**
- **body-parser**
- **uuid**
- **Postman** (API testing)

---

## Project Structure

CRUD-API/
│
├── index.js
├── routes/
│ └── users.js
├── package.json
├── package-lock.json
└── README.md

## API Endpoints

| Method | Endpoint        | Description               |
|------|-----------------|---------------------------|
| GET  | /users          | Retrieve all users        |
| GET  | /users/:id      | Retrieve a single user    |
| POST | /users          | Create a new user         |
| PATCH| /users/:id      | Update an existing user   |
| DELETE | /users/:id    | Delete a user             |

---

## Notes on Current Implementation
- Data is stored in-memory using a JavaScript array

- No database persistence (data resets on server restart)

- Minimal validation and error handling

- Intended as a learning and foundation project

---

## Future Improvements

- Integrating a real database (PostgreSQL / MongoDB)

- Input validation and structured error handling

- Centralized logging and middleware

- Authentication and authorization (JWT)

- Automated tests (Jest / Supertest)

- Dockerization and cloud deployment
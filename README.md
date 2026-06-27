# 📝 Blog Application

A beginner full-stack blog application built with Node.js, Express.js, and EJS. Users can create, edit, view, and delete blog posts through a simple and intuitive interface.

This project demonstrates the core functionality of a blog platform and CRUD (Create, Read, Update, Delete) operations without using a database.

## Features

* Create new blog posts
* View all blog posts
* Edit existing blog posts
* Delete blog posts
* Server-side rendering with EJS
* Clean and responsive user interface
* RESTful routing with Express.js

## Tech Stack

### Frontend

* EJS
* HTML
* CSS
* JavaScript

### Backend

* Node.js
* Express.js

## Preview

![Blog Application](./screenshots/screenshot.png)

## Project Structure

```text
blog-api/
│
├── public/
│   └── styles/
│       └── main.css
│
├── screenshots/
│   └── screenshot.png
│
├── views/
│   ├── index.ejs
│   └── modify.ejs
│
├── index.js
├── server.js
├── package.json
├── package-lock.json
└── README.md
```


## Installation

### 1. Clone the repository

```bash
git clone https://github.com/your-username/blog-application.git
```

### 2. Navigate to the project folder

```bash
cd blog-application
```

### 3. Install dependencies

```bash
npm install
```

### 4. Start the server

```bash
nodemon index.js
nodemon server.js 
```

### 5. Open your browser

```text
http://localhost:3000
```

## How It Works

The application stores blog posts in memory while the server is running. Because no database is used, all blog posts are lost when the server restarts.

This project was created before learning databases and focuses on understanding Express.js routing, EJS templating, and CRUD operations.

## What I Learned

This project helped me practice:

* Express.js routing
* CRUD operations
* RESTful application design
* EJS templating
* Handling form submissions
* Middleware usage
* Server-side rendering
* Dynamic content generation with Node.js

## Future Improvements

* PostgreSQL database integration
* User authentication and authorization
* Blog categories and tags
* Search functionality
* Comments system
* Rich text editor
* Image uploads

## Author

Aditi Chaudhary

---

This project was built as part of my journey learning full-stack web development with Node.js, Express.js, and EJS.

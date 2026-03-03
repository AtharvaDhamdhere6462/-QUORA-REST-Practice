#  Mini Twitter Clone (REST API Based - No Database)

A simple Twitter-like web application built using Node.js and Express. 

This project demonstrates complete RESTful CRUD operations using in-memory data storage.

---

##  Features

- Create new posts
- View all posts
- View single post
- Edit existing posts
- Delete posts
- Unique ID generation using UUID
- RESTful routing
- Method override for PATCH & DELETE

---

## Tech Stack

- Node.js
- Express.js
- EJS
- UUID
- Method-Override

---

## Data Storage

This project does NOT use a database.
Posts are stored in an in-memory JavaScript array.
All data will be lost when the server restarts.

---

##  RESTful Routes

GET     /posts  
GET     /posts/new  
POST    /posts  
GET     /posts/:id  
GET     /posts/:id/edit  
PATCH   /posts/:id  
DELETE  /posts/:id  

---

## Learning Outcomes

- RESTful routing
- Dynamic route parameters
- CRUD operations
- Server-side rendering using EJS
- Middleware usage
- UUID-based unique identification
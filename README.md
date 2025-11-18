# Flask REST API – User Management

This project is a simple REST API built using Flask for managing user data. 
It supports GET, POST, PUT, and DELETE operations and stores users in an in-memory dictionary.

---

## How to Run

### 1. Install Flask
pip install flask

### 2. Run the app
python app.py

The server will start at:
http://127.0.0.1:5000

---

## API Endpoints

###  GET all users
GET /users

###  GET user by ID
GET /users/<id>

### POST – Create a new user
POST /users
Body (JSON):
{
  "name": "John",
  "email": "john@example.com"
}

###  PUT – Update a user
PUT /users/<id>
Body (JSON):
{
  "email": "new@example.com"
}

###  DELETE – Remove a user
DELETE /users/<id>

---

## Testing
Use Postman or cURL to test POST, PUT, and DELETE requests.
GET requests can be tested directly in a browser.

---

## Key Concepts
- Flask routes
- REST API
- HTTP methods
- JSON data handling
- API testing using Postman


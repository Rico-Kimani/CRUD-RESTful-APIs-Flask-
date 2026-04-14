# Event Management API

## Overview

This is a simple RESTful API built with Flask that allows users to manage events.

The API supports full CRUD operations:

* Create events
* Read events
* Update events
* Delete events

Data is stored in-memory using a Python list (no database).

---

## Base URL

http://127.0.0.1:5000

---

## Endpoints

### 1. Get All Events

GET /events

Response (200 OK)
[
{"id": 1, "title": "Tech Meetup"},
{"id": 2, "title": "Python Workshop"}
]

---

### 2. Get Single Event

GET /events/<id>

Response (200 OK)
{
"id": 1,
"title": "Tech Meetup"
}

Error (404 Not Found)
{
"error": "Event not found"
}

---

### 3. Create Event

POST /events

Request Body
{
"title": "Hackathon"
}

Response (201 Created)
{
"id": 3,
"title": "Hackathon"
}

Error (400 Bad Request)
{
"error": "Title is required"
}

---

### 4. Update Event

PATCH /events/<id>

Request Body
{
"title": "Updated Event"
}

Response (200 OK)
{
"id": 1,
"title": "Updated Event"
}

Error (404 Not Found)
{
"error": "Event not found"
}

---

### 5. Delete Event

DELETE /events/<id>

Response (200 OK)
{
"message": "Event deleted"
}

Error (404 Not Found)
{
"error": "Event not found"
}

---

## 🛠️ How to Run

1. Install Flask:
   pip install flask

2. Run the app:
   python app.py

3. Test endpoints using:

* Postman
* curl
* Browser (GET only)

---

## Best Practices Used

* RESTful route naming (/events)
* Proper HTTP status codes
* JSON request/response handling
* Clear error messages
* Separation of concerns in route functions

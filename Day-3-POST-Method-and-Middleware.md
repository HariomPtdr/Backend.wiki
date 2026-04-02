# Day 3 - POST Method & Middleware

## Overview
Learning the POST method to create resources, using middleware to parse JSON request bodies, and implementing in-memory storage.

---

## Dependencies

```json
{
  "express": "^5.2.1"
}
```

---

## Files

### `server.js`
Express server with POST and GET endpoints for `/notes`.

```javascript
const express = require('express');
const app = express();

// Middleware to parse JSON body
app.use(express.json());

// In-memory storage
const notes = [];

// POST - Create a new note
app.post('/notes', (req, res) => {
  const { title, content } = req.body;
  const note = {
    id: notes.length + 1,
    title,
    content
  };
  notes.push(note);
  res.status(201).json(note);
});

// GET - Fetch all notes
app.get('/notes', (req, res) => {
  res.json(notes);
});

app.listen(3000, () => {
  console.log('Server running on port 3000');
});
```

---

## Key Learnings

### POST Method
- Used to **create** new resources
- Data sent in the request body
- Returns `201 Created` status on success

### express.json() Middleware
```javascript
app.use(express.json());
```
- Parses incoming JSON request bodies
- Populates `req.body` with the parsed data
- Required for handling POST requests with JSON payloads

### In-Memory Storage
```javascript
const notes = [];
```
- Simple array to store data temporarily
- Data is lost when server restarts
- Will be replaced with database in later days

### Request/Response Handling
```javascript
// Access request body
const data = req.body;

// Send response with status
res.status(201).json(data);
```

---

## Running the Server

```bash
cd Day3
npm init -y
npm i express
node server.js
```

---

## API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/notes` | Create a new note |
| GET | `/notes` | Fetch all notes |

---

## Testing with Postman

**POST Request:**
- URL: `http://localhost:3000/notes`
- Method: POST
- Headers: `Content-Type: application/json`
- Body (raw JSON):
```json
{
  "title": "My First Note",
  "content": "This is my first note!"
}
```

---

## Next Steps

Proceed to [Day 4 - DELETE, PATCH & Scripts](Day-4-DELETE-PATCH-and-Scripts) to learn about updating, deleting resources, and npm scripts.
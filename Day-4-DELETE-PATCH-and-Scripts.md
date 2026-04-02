# Day 4 - DELETE, PATCH & Scripts

## Overview
Implementing full CRUD operations with DELETE and PATCH methods, URL parameters, and npm scripts for easier development.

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
Entry point for the application.

```javascript
const app = require('./src/app');
const PORT = 3000;

app.listen(PORT, () => {
  console.log(`Server running on port ${PORT}`);
});
```

### `src/app.js`
Main application with full CRUD operations.

```javascript
const express = require('express');
const app = express();

app.use(express.json());
const notes = [];

// POST - Create (201)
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

// GET - Read (200)
app.get('/notes', (req, res) => {
  res.status(200).json(notes);
});

// DELETE - Delete (204)
app.delete('/notes/:index', (req, res) => {
  const index = parseInt(req.params.index);
  notes.splice(index, 1);
  res.status(204).send();
});

// PATCH - Update (200)
app.patch('/notes/:index', (req, res) => {
  const index = parseInt(req.params.index);
  const { title, content } = req.body;

  if (title) notes[index].title = title;
  if (content) notes[index].content = content;

  res.status(200).json(notes[index]);
});

module.exports = app;
```

### `package.json`

```json
{
  "scripts": {
    "dev": "npx nodemon server.js"
  }
}
```

---

## Key Learnings

### DELETE Method
- Used to **delete** resources
- Returns `204 No Content` on success
- Uses URL parameters to identify resource

### PATCH Method
- Used to **partially update** resources
- Returns `200 OK` with updated resource
- Only updates provided fields

### URL Parameters
```javascript
app.delete('/notes/:index', (req, res) => {
  const index = parseInt(req.params.index);
  // Use index to identify resource
});
```

### Status Codes Summary
| Code | Meaning | Usage |
|------|---------|-------|
| 200 | OK | GET, PATCH success |
| 201 | Created | POST success |
| 204 | No Content | DELETE success |

### Module Exports
```javascript
// Export app for testing or importing
module.exports = app;
```

### NPM Scripts
```json
"dev": "npx nodemon server.js"
```
- Run with: `npm run dev`
- Automatically restarts server on file changes

---

## Running the Server

```bash
cd Day4
npm init -y
npm i express
npm run dev
```

---

## API Endpoints

| Method | Endpoint | Status | Description |
|--------|----------|--------|-------------|
| POST | `/notes` | 201 | Create a note |
| GET | `/notes` | 200 | Fetch all notes |
| DELETE | `/notes/:index` | 204 | Delete a note |
| PATCH | `/notes/:index` | 200 | Update a note |

---

## Project Structure

```
Day4/
├── server.js       # Entry point
├── src/
│   └── app.js      # Application logic
└── package.json
```

---

## Next Steps

Proceed to [Day 5 - Status Codes & MongoDB Setup](Day-5-Status-Codes-and-MongoDB-Setup) to learn about HTTP status codes in detail and set up MongoDB.
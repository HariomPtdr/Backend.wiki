# Day 7 - MongoDB Models & Database Operations

## Overview
Creating Mongoose schemas and models, organizing the project structure, and performing persistent CRUD operations on MongoDB.

---

## Dependencies

```json
{
  "express": "^5.2.1",
  "mongoose": "^9.3.3"
}
```

---

## Project Structure

```
Day7/
├── server.js
├── .env
├── package.json
└── src/
    ├── app.js
    ├── config/
    │   └── database.js
    └── Models/
        └── notes.model.js
```

---

## Files

### `src/Models/notes.model.js`
Mongoose schema and model definition.

```javascript
const mongoose = require('mongoose');

const noteSchema = new mongoose.Schema({
  title: {
    type: String,
    required: true
  },
  description: {
    type: String,
    required: true
  }
}, {
  timestamps: true  // Adds createdAt and updatedAt
});

const Note = mongoose.model('Note', noteSchema);

module.exports = Note;
```

### `src/config/database.js`
Database connection configuration.

```javascript
const mongoose = require('mongoose');

const connectDB = async () => {
  try {
    await mongoose.connect(process.env.MONGODB_URI);
    console.log('Connected to MongoDB');
  } catch (error) {
    console.error('MongoDB connection error:', error);
    process.exit(1);
  }
};

module.exports = connectDB;
```

### `src/app.js`
Routes with async Mongoose operations.

```javascript
const express = require('express');
const Note = require('./Models/notes.model');
const app = express();

app.use(express.json());

// POST - Create note
app.post('/notes', async (req, res) => {
  try {
    const { title, description } = req.body;
    const note = new Note({ title, description });
    await note.save();
    res.status(201).json(note);
  } catch (error) {
    res.status(400).json({ error: error.message });
  }
});

// GET - Fetch all notes
app.get('/notes', async (req, res) => {
  try {
    const notes = await Note.find();
    res.json(notes);
  } catch (error) {
    res.status(500).json({ error: error.message });
  }
});

module.exports = app;
```

### `server.js`
Entry point with database connection.

```javascript
require('dotenv').config();
const connectDB = require('./src/config/database');
const app = require('./src/app');
const PORT = process.env.PORT || 3000;

// Connect to database
connectDB();

app.listen(PORT, () => {
  console.log(`Server running on port ${PORT}`);
});
```

---

## Key Learnings

### Mongoose Schema

```javascript
const noteSchema = new mongoose.Schema({
  title: String,
  description: String
}, { timestamps: true });
```

**Schema Types:**
- `String` - Text data
- `Number` - Numeric values
- `Boolean` - true/false
- `Date` - Date values
- `ObjectId` - MongoDB document references
- `Array` - Lists of values

**Schema Options:**
- `required: true` - Field must be provided
- `default: value` - Default value if not provided
- `timestamps: true` - Auto-add createdAt and updatedAt

### Mongoose Model

```javascript
const Note = mongoose.model('Note', noteSchema);
```
- Creates a model from schema
- Maps to MongoDB collection ('notes')

### Database Operations

#### Create
```javascript
const note = new Note({ title, description });
await note.save();
```

#### Read
```javascript
// Find all
const notes = await Note.find();

// Find by ID
const note = await Note.findById(id);

// Find with filter
const notes = await Note.find({ title: 'My Note' });
```

#### Update
```javascript
// Update by ID
await Note.findByIdAndUpdate(id, { title: 'New Title' });

// Update with options
await Note.findByIdAndUpdate(id, updates, { new: true });
```

#### Delete
```javascript
await Note.findByIdAndDelete(id);
```

### Organized Project Structure

| Folder | Purpose |
|--------|---------|
| `config/` | Database configurations |
| `Models/` | Mongoose schemas and models |
| Root | Entry points and config files |

### Async/Await Pattern

```javascript
app.post('/notes', async (req, res) => {
  try {
    const note = new Note(req.body);
    await note.save();
    res.status(201).json(note);
  } catch (error) {
    res.status(400).json({ error: error.message });
  }
});
```

---

## Running the Server

```bash
cd Day7
npm init -y
npm i express
npm i mongoose
npm run dev
```

---

## API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/notes` | Create note in MongoDB |
| GET | `/notes` | Fetch all notes from MongoDB |

---

## Testing with Postman

**POST Request:**
- URL: `http://localhost:3000/notes`
- Method: POST
- Headers: `Content-Type: application/json`
- Body:
```json
{
  "title": "MongoDB Note",
  "description": "This is stored in MongoDB!"
}
```

**GET Request:**
- URL: `http://localhost:3000/notes`
- Method: GET

---

## Summary

By Day 7, you have:
- Set up MongoDB Atlas cloud database
- Connected Express to MongoDB using Mongoose
- Created schemas and models
- Implemented persistent CRUD operations
- Organized code with proper structure
- Used environment variables for security

---

## Next Steps

Congratulations on completing the 7-day Backend Learning Journey!

You can now:
- Add more CRUD operations (PUT, DELETE, PATCH)
- Implement authentication
- Add data validation
- Create relationships between collections
- Deploy to a cloud platform

Back to [Home](Home)
# Day 6 - MongoDB Connection & Environment Variables

## Overview
Connecting the Express application to MongoDB Atlas and using environment variables to protect sensitive data.

---

## Dependencies

```json
{
  "express": "^5.2.1",
  "mongoose": "^9.3.3"
}
```

---

## Files

### `server.js`
Server with MongoDB connection.

```javascript
const mongoose = require('mongoose');
const app = require('./src/app');
const PORT = 3000;

// MongoDB Connection
mongoose.connect('mongodb+srv://username:password@cluster.mongodb.net/backend_learning')
  .then(() => console.log('Connected to MongoDB'))
  .catch((err) => console.error('MongoDB connection error:', err));

app.listen(PORT, () => {
  console.log(`Server running on port ${PORT}`);
});
```

### `src/app.js`
Basic Express app export.

```javascript
const express = require('express');
const app = express();

app.use(express.json());

// Routes will be added here

module.exports = app;
```

### `.env`
Environment variables file (not committed to Git).

```
MONGODB_URI=mongodb+srv://username:password@cluster.mongodb.net/backend_learning
PORT=3000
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

### Mongoose Connection

```javascript
const mongoose = require('mongoose');

mongoose.connect('your_mongodb_uri')
  .then(() => console.log('Connected to MongoDB'))
  .catch((err) => console.error('Connection error:', err));
```

### Environment Variables with dotenv

1. **Install dotenv**
   ```bash
   npm install dotenv
   ```

2. **Create `.env` file**
   ```
   MONGODB_URI=your_connection_string
   PORT=3000
   ```

3. **Load in server.js**
   ```javascript
   require('dotenv').config();

   const mongoUri = process.env.MONGODB_URI;
   const port = process.env.PORT || 3000;
   ```

4. **Update connection**
   ```javascript
   mongoose.connect(process.env.MONGODB_URI)
     .then(() => console.log('Connected to MongoDB'))
     .catch((err) => console.error('Connection error:', err));
   ```

### .gitignore

Add `.env` to `.gitignore` to prevent committing sensitive data:

```
node_modules/
.env
```

### Why Environment Variables?

- **Security**: Keep passwords and secrets out of code
- **Flexibility**: Different configs for dev/staging/production
- **Collaboration**: Each developer can have local settings
- **Deployment**: Easy to configure on hosting platforms

---

## Running the Server

```bash
cd Day6
npm init -y
npm i express
npm i mongoose
npm run dev
```

---

## Expected Output

```
Connected to MongoDB
Server running on port 3000
```

---

## Next Steps

Proceed to [Day 7 - MongoDB Models & Database Operations](Day-7-MongoDB-Models-and-Database-Operations) to create Mongoose models and perform CRUD operations on the database.
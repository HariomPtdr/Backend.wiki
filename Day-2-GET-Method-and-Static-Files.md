# Day 2 - GET Method & Static Files

## Overview
Learning the GET method to retrieve resources, working with status codes, and serving static HTML files.

---

## Dependencies

```json
{
  "express": "^5.2.1",
  "nodemon": "^3.1.14"
}
```

---

## Files

### `server.js`
Express server with GET routes for `/` and `/users`.

```javascript
const express = require('express');
const app = express();

// Route for home page
app.get('/', (req, res) => {
  res.send('Welcome to Day 2!');
});

// Route for users
app.get('/users', (req, res) => {
  res.json([
    { id: 1, name: 'Alice' },
    { id: 2, name: 'Bob' }
  ]);
});

app.listen(3000, () => {
  console.log('Server running on port 3000');
});
```

### `about.html`
Static HTML file served from the project.

---

## Key Learnings

### GET Method
- Used to **retrieve** resources from the server
- Data is sent via URL parameters
- Idempotent operation (multiple calls produce same result)

### Status Codes
- `200 OK` - Request succeeded

### JSON Responses
```javascript
res.json({ key: 'value' });  // Sends JSON data
```

### Testing with Postman
- Install Postman from [postman.com](https://www.postman.com/)
- Create requests to test your endpoints
- View responses and status codes

---

## Running the Server

```bash
cd Day2
npm init -y
npm i express
npx nodemon server.js
```

---

## API Endpoints

| Method | Endpoint | Response |
|--------|----------|----------|
| GET | `/` | Welcome message |
| GET | `/users` | JSON array of users |

---

## Next Steps

Proceed to [Day 3 - POST Method & Middleware](Day-3-POST-Method-and-Middleware) to learn about creating resources and parsing request bodies.
# Day 1 - Basic Server Setup

## Overview
The first step in the backend journey - setting up a basic Express server that listens on port 3000.

---

## Dependencies

```json
{
  "express": "^5.2.1"
}
```

---

## Files

### `app.js`
Basic Express server listening on port 3000.

```javascript
const express = require('express');
const app = express();

app.listen(3000, () => {
  console.log('Server is running on port 3000');
});
```

### `package.json`
Project configuration with Express dependency.

---

## Key Learnings

1. **Requiring Express** - How to import the Express module
2. **Creating an Express app** - `const app = express()`
3. **Starting a server** - `app.listen(port, callback)`
4. **Port configuration** - Running on port 3000

---

## Running the Server

```bash
cd Day1
npm init -y
npm i express
node app.js
```

Visit `http://localhost:3000` in your browser.

---

## Next Steps

Proceed to [Day 2 - GET Method & Static Files](Day-2-GET-Method-and-Static-Files) to learn about handling GET requests and serving static files.
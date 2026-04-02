# Backend Learning Journey Wiki

Welcome to the **Backend Learning Journey** wiki! This is a comprehensive resource documenting a 7-day progression from basic server setup to MongoDB integration using Node.js and Express.js.

---

## Quick Navigation

- [Day 1 - Basic Server Setup](Day-1-Basic-Server-Setup)
- [Day 2 - GET Method & Static Files](Day-2-GET-Method-and-Static-Files)
- [Day 3 - POST Method & Middleware](Day-3-POST-Method-and-Middleware)
- [Day 4 - DELETE, PATCH & Scripts](Day-4-DELETE-PATCH-and-Scripts)
- [Day 5 - Status Codes & MongoDB Setup](Day-5-Status-Codes-and-MongoDB-Setup)
- [Day 6 - MongoDB Connection & Environment Variables](Day-6-MongoDB-Connection-and-Environment-Variables)
- [Day 7 - MongoDB Models & Database Operations](Day-7-MongoDB-Models-and-Database-Operations)

---

## Project Overview

This repository documents day-by-day backend development learning, covering:

| Technology | Purpose |
|------------|---------|
| **Node.js** | Runtime environment |
| **Express.js** | Web framework |
| **MongoDB** | Database |
| **Mongoose** | MongoDB ODM |
| **Postman** | API testing |

---

## Repository Structure

Each day's folder is self-contained and can be run independently:

```
Backend/
├── Day1/          # Basic server setup
├── Day2/          # GET method & static files
├── Day3/          # POST method & middleware
├── Day4/          # DELETE, PATCH & scripts
├── Day5/          # Status codes & MongoDB setup
├── Day6/          # MongoDB connection & .env
├── Day7/          # Mongoose models & CRUD
├── postman/       # Postman collections
└── .postman/      # Postman configuration
```

---

## Learning Progression

| Day | Topic | Key Concepts |
|-----|-------|--------------|
| 1 | Basic Server | Express setup, port listening |
| 2 | GET Method | Routes, JSON responses, Postman |
| 3 | POST Method | Middleware, `req.body`, in-memory storage |
| 4 | DELETE/PATCH | Full CRUD, URL params, npm scripts |
| 5 | MongoDB Setup | Status codes, Atlas & Compass setup |
| 6 | Database Connection | `.env`, `dotenv`, Mongoose connection |
| 7 | Models & Operations | Schemas, persistent storage, async/await |

---

## How to Run

Each day's folder can be run independently:

```bash
cd DayX
npm init -y
npm i express
npm run dev        # Days 4-7 (uses nodemon)
# OR
node server.js     # Days 1-3
```

---

## API Endpoints (Day 7)

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/notes` | Create a new note |
| GET | `/notes` | Fetch all notes |
| DELETE | `/notes/:id` | Delete a note |
| PATCH | `/notes/:id` | Update a note |

---

## Related Resources

- [Express.js Documentation](https://expressjs.com/)
- [MongoDB Documentation](https://docs.mongodb.com/)
- [Mongoose Documentation](https://mongoosejs.com/)
- [Node.js Documentation](https://nodejs.org/docs/)

---

## Contributing

This is a personal learning repository. Feel free to explore the code and use it as a reference for your own backend learning journey!

---

*Last updated: April 2026*

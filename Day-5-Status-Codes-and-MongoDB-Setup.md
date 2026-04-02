# Day 5 - Status Codes & MongoDB Setup

## Overview
Deep dive into HTTP status codes and setting up MongoDB Atlas cloud database with MongoDB Compass GUI.

---

## Dependencies

```json
{
  "express": "^5.2.1"
}
```

---

## Files
- `server.js` - Entry point
- `src/app.js` - Same CRUD operations as Day 4

---

## HTTP Status Codes

### 2xx - Success
| Code | Name | Meaning |
|------|------|---------|
| 200 | OK | Request succeeded |
| 201 | Created | Resource created successfully |
| 204 | No Content | Request succeeded, no content to return |

### 3xx - Redirection
| Code | Name | Meaning |
|------|------|---------|
| 301 | Moved Permanently | Resource moved to new URL |
| 302 | Found | Resource temporarily moved |
| 304 | Not Modified | Cached version is valid |

### 4xx - Client Errors
| Code | Name | Meaning |
|------|------|---------|
| 400 | Bad Request | Invalid request syntax |
| 401 | Unauthorized | Authentication required |
| 403 | Forbidden | Access denied |
| 404 | Not Found | Resource doesn't exist |
| 409 | Conflict | Request conflicts with current state |
| 422 | Unprocessable | Validation errors |

### 5xx - Server Errors
| Code | Name | Meaning |
|------|------|---------|
| 500 | Internal Server Error | Generic server error |
| 502 | Bad Gateway | Invalid response from upstream |
| 503 | Service Unavailable | Server temporarily down |
| 504 | Gateway Timeout | Upstream server timeout |

---

## MongoDB Setup

### MongoDB Atlas (Cloud Database)

1. **Sign Up**
   - Go to [mongodb.com/cloud/atlas](https://www.mongodb.com/cloud/atlas)
   - Create a free account

2. **Create Cluster**
   - Click "Build a Database"
   - Choose M0 (Free Tier)
   - Select your preferred cloud provider and region

3. **Configure Security**
   - Create a database user (username and password)
   - Add IP address to whitelist (or `0.0.0.0/0` for all)

4. **Get Connection String**
   - Click "Connect" → "Drivers"
   - Copy the connection string
   - Format:
   ```
   mongodb+srv://username:password@cluster.mongodb.net/database_name
   ```

### MongoDB Compass (GUI)

1. **Download**
   - Get from [mongodb.com/products/compass](https://www.mongodb.com/products/compass)

2. **Connect**
   - Open Compass
   - Paste your MongoDB Atlas connection string
   - Click "Connect"

3. **Features**
   - Visual database browser
   - Query builder
   - Document editor
   - Performance metrics

---

## Database Creation

1. In Atlas/Compass, create a new database
2. Create collections (tables)
3. Sample structure:
   ```
   Database: backend_learning
   └── Collection: notes
   ```

---

## Running the Server

```bash
cd Day5
npm init -y
npm i express
npm run dev
```

---

## Next Steps

Proceed to [Day 6 - MongoDB Connection & Environment Variables](Day-6-MongoDB-Connection-and-Environment-Variables) to connect your Express app to MongoDB.
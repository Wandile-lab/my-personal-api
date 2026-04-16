# Personal API

##  Overview
This project is a simple REST API built using Node.js and Express, deployed on a Linux server with Nginx reverse proxy and PM2 for process management.

---

##  Live URL
http://34.35.64.90/

---

## Tech Stack
- Node.js
- Express.js
- Nginx (reverse proxy)
- PM2 (process manager)
- Ubuntu Linux

---

## API Endpoints

### GET /
Returns API status

```json
{
  "message": "API is running"
}
```
### GET /
Returns system health status

```json
{
  "message": "healthy"
}
```

### GET /me
Returns personal information

```json
{
  "name": "Wandile [Your Surname]",
  "email": "wandilen158@gmail.com",
  "github": "https://github.com/Wandile-lab"
}
```
---

### Deployment Setup
App runs on port 3000 (not publicly exposed)
Nginx proxies traffic from port 80 → 3000
PM2 keeps the app running in background

### Running Locally
```
npm install
node index.js
```
---

### App runs on
```
(http://localhost:3000)
```
---
### Notes
All endpoints return JSON only
All responses return HTTP 200
App is behind Nginx reverse proxy

---

### PM2 running
```
pm2 list
```

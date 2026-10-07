# Overview

The Jumpstart backend is built using Node.js and Express.js. The backend is responsible for processing requests from the React frontend and providing API endpoints for the application.

During local development, the backend runs on:

    http://localhost:5000

# Technologies

The back-end currently uses:

    Node.js
    Express.js
    CORS
    Nodemon

# Back-end Structure
    server/
    ├── routes/
    │   └── hello.js
    |   └── comments.js
    |   └── contributions.js
    |   └── projects.js
    |   └── users.js
    ├── server.js
    ├── package.json
    └── package-lock.json

# Running Back-End
From the server directory:

    npm install

Then start the development server:

    npm run dev

The back-end should run on:

    http://localhost:5000

# API Test

The current test endpoint is:

    GET /api/hello

A successful request returns:

    {
      "message": "Hello from the Jumpstart backend!"
    }

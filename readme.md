# Todo App (Full Stack)

**My first full-stack project:** a todo app built with the MERN stack (MongoDB, Express, React, Node.js), with user sign-up, login and private todo lists for each user.

**Live demo:** https://todo-app-full-stack-amber.vercel.app

## Features

- Sign up, log in and log out
- Passwords hashed with bcryptjs
- JWT-based authentication
- Create, view, update and delete todos
- Each user sees only their own todos

## Tech Stack

| Part | Tech |
|------|------|
| Frontend | React, Vite, React Router, Axios, React Hot Toast |
| Backend | Node.js, Express, Mongoose, Zod, bcryptjs, JSON Web Token, cookie-parser, CORS |
| Database | MongoDB |
| Hosting | Vercel (frontend) |

## What I learned and used in the project

### Backend

1. Made with MERN stack.
2. Learned how to make models using mongoose and use routes, middlewares and controllers.
3. Used the concept of REST APIs and Postman for testing the backend.
4. Validated username, email and password using Zod Library.
5. Used bcryptjs for hashing the password (encrypting the pwd in database).
6. Authenticated credentials of user from DB.
7. Generated token for login and logout using JWT.
8. Used CORS middleware for connecting backend and frontend.
9. Used middlewares for authorization (user sees only their todos, and not someone else's).

### Frontend

1. Used react-router-dom package for defining routes of different pages like home, login, etc.
2. Used axios for API handling in frontend.
3. Used React Hot Toast for prompts on screen.

## API Routes

| Method | Route | Description |
|--------|-------|-------------|
| POST | `/user/signup` | Register a new user |
| POST | `/user/login` | Log in |
| GET | `/user/logout` | Log out |
| POST | `/todo/create` | Create a todo (login required) |
| GET | `/todo/fetch` | Get your todos (login required) |
| PUT | `/todo/update/:id` | Update a todo (login required) |
| DELETE | `/todo/delete/:id` | Delete a todo (login required) |

## Project Structure

```
backend/
  controllers/   todo & user logic
  jwt/           token generation
  middlewares/   authorization
  models/        mongoose models (todo, user)
  routes/        todo & user routes
  index.js       server entry
frontend/
  src/components/  Home, Login, Signup, PageNotFound
  src/App.jsx      routes
```

## Use my code

*My code is open to use.* Download the full project and create `.env` files in `backend` and `frontend` with these variables:

**frontend/.env**
```
VITE_API_URL=    # URL at which your backend is hosted
```

**backend/.env**
```
PORT=            # your port number
MONGODB_URI=     # your MongoDB URL
JWTsecretKey=    # your secret key
Frontend_URL=    # URL at which your frontend is hosted
```

Then run:

```bash
cd backend && npm install && npm start
cd frontend && npm install && npm run dev
```

Happy Coding!

Original author: Devansh Ojha ;)

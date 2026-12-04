# BlogSpace – Full-Stack Blog Application (CRUD Operations)

A full-stack blog application built as an internship learning project. Users can register, log in, publish blog posts, browse posts, edit or delete their own posts, and search/filter the blog list.

## Features

- User registration and login
- Password hashing with bcryptjs
- JWT-based authentication
- Create, read, update and delete blog posts
- Blog ownership checks: users can edit/delete only their own posts
- Search blogs by title
- Filter blogs by category
- MongoDB database integration

## Tech Stack

- Frontend: HTML, CSS, JavaScript
- Backend: Node.js, Express.js
- Database: MongoDB, Mongoose
- Authentication: JSON Web Token (JWT), bcryptjs
- Testing: Postman
- Version control: Git and GitHub

## Project Structure

```text
full-stack-blog-crud/
├── backend/
│   ├── config/db.js
│   ├── middleware/authMiddleware.js
│   ├── models/Blog.js
│   ├── models/User.js
│   ├── routes/blogRoutes.js
│   ├── routes/userRoutes.js
│   ├── .env.example
│   ├── package.json
│   └── server.js
├── frontend/
│   ├── index.html
│   ├── script.js
│   └── style.css
└── README.md
```

## Setup Instructions

### 1. Requirements
Install Node.js and npm. Create a MongoDB Atlas cluster or use a local MongoDB instance.

### 2. Configure the backend
```bash
cd backend
npm install
```
Copy `.env.example` to a new file named `.env`, then enter your MongoDB connection string and a strong JWT secret. Never upload `.env` to GitHub.

### 3. Start the backend
```bash
npm run dev
```
The API runs at `http://localhost:5000`.

### 4. Open the frontend
Open `frontend/index.html` in a browser, or use the VS Code Live Server extension.

## API Reference

Base URL: `http://localhost:5000/api`

| Method | Endpoint | Purpose | Authentication |
|---|---|---|---|
| POST | `/users/register` | Register user | No |
| POST | `/users/login` | Log in | No |
| GET | `/blogs` | Get all blogs | No |
| GET | `/blogs/:id` | Get one blog | No |
| POST | `/blogs` | Create blog | Bearer token |
| PUT | `/blogs/:id` | Update own blog | Bearer token |
| DELETE | `/blogs/:id` | Delete own blog | Bearer token |

Optional query parameters for `GET /blogs`:
- `search=keyword`
- `category=Technology`

## Manual Testing Checklist

1. Register a new user.
2. Log in and confirm a token is returned.
3. Create a blog with a title, content and category.
4. Confirm it appears in the blog list.
5. Edit the blog and verify the updated content.
6. Delete the blog and verify it disappears.
7. Search by a title keyword.
8. Filter by category.
9. Register a second user and verify they cannot edit or delete the first user's post.

## GitHub Upload

From the project root:
```bash
git init
git add .
git commit -m "Build full-stack blog CRUD application"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/full-stack-blog-crud.git
git push -u origin main
```

Replace `YOUR-USERNAME` with your GitHub username and create the empty repository on GitHub first.

## Learning Outcome

This project provides hands-on practice with REST API development, MongoDB CRUD operations, authentication middleware, frontend/backend integration, and Git-based project management.

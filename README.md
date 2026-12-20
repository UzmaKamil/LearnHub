# LearnHub

A learning management system built with the MERN stack. Students browse courses, enroll and track their progress. Instructors publish courses and lessons. Admins manage users and courses and view analytics.

## Features

| Role | What they can do |
| --- | --- |
| Visitor | Browse, search and filter courses, read course details, create an account |
| Student | Enroll, open lessons, download PDF notes, mark lessons as done, see progress |
| Instructor | Create, edit and delete their own courses, add and delete lessons, attach PDF notes |
| Admin | See analytics, change user roles, delete users, manage every course |

The price of a course is shown for information only. There is no payment step.

## Technologies

- **Frontend:** React 19, React Router, React Bootstrap, Axios, Vite
- **Backend:** Node.js, Express 5, Mongoose, JSON Web Tokens, bcryptjs, Multer
- **Database:** MongoDB
- **API testing:** Postman

## Project structure

```
learnhub/
├── backend/
│   ├── config/         database connection, environment check
│   ├── controllers/    what each endpoint does
│   ├── middleware/     JWT check, role check, PDF upload, error handling
│   ├── models/         User, Course, Enrollment
│   ├── routes/         URL to controller mapping
│   ├── scripts/        demo data, first admin account
│   ├── uploads/        PDF notes (not committed)
│   └── server.js
├── frontend/
│   └── src/
│       ├── components/ reusable parts such as CourseCard and FormField
│       ├── context/    the logged-in user
│       ├── pages/      one file per page
│       ├── routes/     page routes and ProtectedRoute
│       └── services/   Axios calls to the API
└── postman/            API test collection
```

## Installation

You need Node.js 20.19 or newer and a MongoDB database. MongoDB can be installed locally, hosted free on MongoDB Atlas, or run with Docker:

```bash
docker run -d --name learnhub-mongo -p 127.0.0.1:27017:27017 mongo:7
```

1. Install the packages:

   ```bash
   npm run install-all
   ```

2. Create the settings file, then open `backend/.env` and set `JWT_SECRET` to a long random string. The file shows a command that generates one.

   ```bash
   cp backend/.env.example backend/.env
   ```

3. Add demo accounts and courses:

   ```bash
   npm run seed --prefix backend
   ```

4. Start the API and the React app in two terminals:

   ```bash
   npm run dev --prefix backend
   ```

   ```bash
   npm run dev --prefix frontend
   ```

5. Open http://localhost:5173.

### Demo accounts

Every demo account uses the `SEED_PASSWORD` from `backend/.env`.

| Role | Email |
| --- | --- |
| Admin | admin@learnhub.test |
| Instructor | ayesha@learnhub.test, usman@learnhub.test |
| Student | bilal@learnhub.test, sana@learnhub.test, hamza@learnhub.test |

To start again with fresh demo data (this deletes everything in the database):

```bash
npm run seed --prefix backend -- --reset
```

## API

All endpoints start with `/api`. Protected endpoints need the header `Authorization: Bearer <token>`.

| Method | Endpoint | Access |
| --- | --- | --- |
| POST | `/register` | Public |
| POST | `/login` | Public |
| GET | `/me` | Logged in |
| GET | `/courses?search=&category=` | Public |
| GET | `/courses/:id` | Public |
| GET | `/courses/mine` | Instructor, admin |
| POST | `/courses` | Instructor, admin |
| PUT | `/courses/:id` | Course owner, admin |
| DELETE | `/courses/:id` | Course owner, admin |
| GET | `/courses/:id/lessons` | Enrolled student, course owner, admin |
| GET | `/courses/:id/lessons/:lessonId/file` | Enrolled student, course owner, admin |
| POST | `/courses/:id/lessons` | Course owner, admin |
| DELETE | `/courses/:id/lessons/:lessonId` | Course owner, admin |
| POST | `/enroll` | Student |
| GET | `/my-courses` | Student |
| PUT | `/my-courses/:courseId/lessons/:lessonId` | Student |
| GET | `/analytics` | Admin |
| GET | `/users` | Admin |
| PUT | `/users/:id/role` | Admin |
| DELETE | `/users/:id` | Admin |

Errors always have the same shape, so the React forms can show them next to the right field:

```json
{ "message": "Please correct the highlighted fields.", "errors": { "email": "Enter a valid email address" } }
```

### Testing the API

1. Start the API with the demo data in place.
2. In Postman, import `postman/LearnHub.postman_collection.json`.
3. In the collection variables, set `demoPassword` to your `SEED_PASSWORD`.
4. Run the whole collection. It removes everything it creates.

## Deployment

In production, Express serves both the API and the built React app, so one Node.js web service is enough (for example on Render or Railway), with MongoDB Atlas as the database.

| Setting | Value |
| --- | --- |
| Build command | `npm run build` |
| Start command | `npm start` |
| `NODE_ENV` | `production` |
| `MONGO_URI` | your Atlas connection string |
| `JWT_SECRET` | a new random string, different from the local one |

To try the production version locally:

```bash
npm run build
```

```bash
NODE_ENV=production npm start
```

Then open http://localhost:5001.

Demo data is blocked in production. Create the first admin by setting `ADMIN_NAME`, `ADMIN_EMAIL` and `ADMIN_PASSWORD`, then running this once:

```bash
npm run create-admin --prefix backend
```

PDF notes are saved in `backend/uploads`. Many free hosting plans clear local files on every restart, so attach a persistent disk if the notes must be kept.

## Security notes

- Passwords are hashed with bcrypt and never returned by the API.
- The JWT secret and database address are read from `.env`, which is not committed.
- The role is read from the database on every request, so a role change or deleted account takes effect immediately.
- Nobody can register as an admin.
- Frontend route protection is for convenience. Express checks every rule again.

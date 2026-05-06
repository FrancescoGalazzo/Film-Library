# 🎬 Film Library — Full‑Stack Web Application

A full‑stack **Film Library** web application built with **React** on the front‑end and **Node.js + Express + SQLite** on the back‑end, with multi‑user authentication powered by **Passport.js**.

This project was developed as the *Lab* assignment for the courses **Web Applications I** (academic year **2021/2022**) at **Politecnico di Torino**.

The application allows authenticated users to keep track of the films they have watched (or want to watch), mark favorites, rate them with stars, store the date on which each film was seen, and quickly filter the collection through a sidebar of predefined views.

---

## 📑 Table of Contents

- [Overview](#-overview)
- [Features](#-features)
- [Tech Stack](#-tech-stack)
- [Repository Structure](#-repository-structure)
- [Getting Started](#-getting-started)
- [Server-side APIs](#-serverside-apis)
- [Database](#-database)
- [Registered Users](#registered-users)
- [Front-end Routes](#-frontend-routes)
- [Implementation Roadmap](#-implementation-roadmap-lab-1--lab-2)
- [Validation Rules](#-validation-rules)
- [Possible Improvements](#-possible-improvements)
- [Author](#-author)
- [License](#-license)

---

## 🧭 Overview

The Film Library is divided in two cooperating parts kept inside two top‑level sub‑directories — `client/` and `server/` — exactly as required by the BigLab template.

- The **client** is a Single Page Application written in React 18 that uses React‑Bootstrap for the UI, React Router v6 for client‑side routing and Day.js for date handling.
- The **server** is a REST API built with Express that exposes the CRUD operations on the `films` collection, persists data in an **SQLite** database (`films.db`) and protects the routes with a session‑based authentication strategy implemented through `passport-local`.

The two parts communicate over **HTTP + JSON**. CORS is configured so that the front‑end (running on `http://localhost:3000`) can talk to the back‑end (running on `http://localhost:3001`) and reuse the same login session through cookies.

---

## ✨ Features

### Graphical User Interface
- A top **navigation bar** with the application logo, an (unused) search box and the user icon used for login/logout.
- A **sidebar** containing the available filters.
- A **main area** that lists the films of the currently logged‑in user.
- A floating **“+” button** to navigate to the *add a new film* page.

### Each film displays:
- Its **title** — printed in red whenever the film is marked as favorite.
- A **checkbox** to toggle the favorite state in‑line.
- The **watch date** (if set), formatted as `Month D, Yr` (e.g. `March 24, 2022`).
- The **rating** rendered as five stars (filled / empty depending on the score).
- An **edit** (pencil) icon and a **delete** (trash) icon per row.

### Filters (sidebar / routes)
| Filter            | Behaviour                                                          |
|-------------------|--------------------------------------------------------------------|
| **All**           | Show every film of the user (default view).                        |
| **Favorites**     | Show only the films marked as favorite.                            |
| **Best Rated**    | Show only the films whose rating equals 5/5.                       |
| **Seen Last Month** | Show only the films whose watch date falls in the last month.    |
| **Unseen**        | Show only the films without a watch date.                          |

### CRUD operations
- **Create** a new film through a validated form (separate route `/add`).
- **Read** the films from the database, optionally filtered server‑side.
- **Update** a film either with a full edit form (`/edit/:filmId`) or in‑line:
  - toggling the *favorite* checkbox,
  - clicking on a star to change the rating (no API call is performed when the user clicks the currently assigned rating).
- **Delete** a film through the trash icon.

### Authentication
- Login form with email + password validation.
- Session cookie stored client‑side, verified on every protected route.
- Logout button reachable from the navigation bar.
- A non‑authenticated user is automatically redirected to `/login`; once logged in he/she only sees his/her own films.

---

## 🛠 Tech Stack

### Front‑end (`/client`)
- [React 18](https://react.dev/)
- [React Router v6](https://reactrouter.com/)
- [React‑Bootstrap 2](https://react-bootstrap.github.io/) + [Bootstrap 5](https://getbootstrap.com/) + [Bootstrap Icons](https://icons.getbootstrap.com/)
- [Day.js](https://day.js.org/) for date formatting
- Native `fetch` API for the HTTP calls (no Axios)
- React **Context API** (`messageCtx`) used as a tiny global store to surface error messages in a Bootstrap `Toast`

### Back‑end (`/server`)
- [Node.js](https://nodejs.org/) + [Express 4](https://expressjs.com/)
- [SQLite3](https://www.sqlite.org/) via `sqlite3` driver
- [Passport.js](https://www.passportjs.org/) with `passport-local` strategy
- [express-session](https://www.npmjs.com/package/express-session) for cookie‑based sessions
- [express-validator](https://express-validator.github.io/) for input validation
- `cors`, `morgan`, `dayjs`, `express-delay` (optional, for testing latency)
- Password hashing with the built‑in **`crypto.scrypt`** module (no plain‑text passwords are stored)

---

## 📁 Repository Structure

```
Film-Library/
├── README.md                  ← this file
├── .gitignore
│
├── client/                    ← React Single Page Application
│   ├── package.json
│   ├── public/
│   └── src/
│       ├── App.js             ← top-level component, routing, auth state
│       ├── App.css
│       ├── API.js             ← thin wrapper around fetch() for every endpoint
│       ├── messageCtx.js      ← React Context used to bubble up error messages
│       ├── index.js / index.css
│       ├── models/
│       │   └── Film.js        ← Film constructor (with dayjs serialization helper)
│       └── components/
│           ├── Navigation.js  ← top navbar + login/logout button
│           ├── Filters.js     ← sidebar filter list (uses <Link> for routing)
│           ├── FilmLibrary.js ← table of films and per-row controls
│           ├── FilmForm.js    ← controlled form used both for add & edit
│           ├── Auth.js        ← login form
│           └── PageLayout.js  ← Default / Main / Add / Edit / Login / NotFound / Loading layouts
│
└── server/                    ← Express REST API
    ├── package.json
    ├── server.js              ← entry point, routing, Passport configuration
    ├── dao-films.js           ← Data Access Object for the films table
    ├── dao-users.js           ← Data Access Object for the users table
    ├── db.js                  ← SQLite connection
    ├── films.db               ← pre‑populated SQLite database
    └── test-api.http          ← REST Client requests to test the API
```

---

## 🚀 Getting Started

### Prerequisites
- **Node.js** ≥ 16
- **npm** ≥ 8
- (Optional) [DB Browser for SQLite](https://sqlitebrowser.org/) or [SQLiteStudio](https://sqlitestudio.pl/) if you wish to inspect `films.db`.

### 1. Clone the repository
```bash
git clone https://github.com/FrancescoGalazzo/Film-Library.git
cd Film-Library
```

### 2. Start the back‑end
```bash
cd server
npm install
nodemon server.js          # or:  node server.js
```
The API listens on **`http://localhost:3001/`**.

### 3. Start the front‑end (in a second terminal)
```bash
cd client
npm install
npm start
```
The React development server opens **`http://localhost:3000/`** in your browser.

> The front‑end expects the back‑end to be running locally on port `3001`. CORS is already configured to accept requests from `http://localhost:3000` with credentials.

---

## Registered Users

Here you can find a list of the users already registered inside the provided database. This information will be used during the fourth week, when you will have to deal with authentication.
If you decide to add additional users, please remember to add them to this table (with **plain-text password**)!

| email | password | name |
|-------|----------|------|
| john.doe@polito.it | password | John |
| mario.rossi@polito.it | password | Mario |
| testuser@polito.it | password | Testuser |

---

## 🌐 Server‑side APIs

All endpoints exchange JSON. Routes marked with 🔒 require an authenticated session; they answer `401 Not authorized` otherwise. Data validation is performed with `express-validator`; on validation errors the server responds with `422 Unprocessable Entity` and a body of the form `{ "error": "<message>" }`.

### Authentication

#### `POST /api/sessions`
Performs the login.
- Request body:
  ```json
  { "username": "john.doe@polito.it", "password": "password" }
  ```
- Success response (`200`): the user object `{ id, username, name }`.
- Error response (`401`): `{ "error": "Incorrect username or password" }`.

#### `GET /api/sessions/current`
Checks whether the user is still logged in.
- Success (`200`): the user object.
- Error (`401`): `{ "error": "Not authenticated" }`.

#### `DELETE /api/sessions/current`
Performs the logout. Always returns `200 {}`.

### Filters

#### `GET /api/filters`
Returns the dictionary of available filters (id + label). This is consumed by the front‑end so that filters can be defined in a single place (the back‑end is the *source of truth*).
- Success (`200`):
  ```json
  {
    "filter-all":       { "label": "All",             "id": "filter-all" },
    "filter-favorite":  { "label": "Favorites",       "id": "filter-favorite" },
    "filter-best":      { "label": "Best Rated",      "id": "filter-best" },
    "filter-lastmonth": { "label": "Seen Last Month", "id": "filter-lastmonth" },
    "filter-unseen":    { "label": "Unseen",          "id": "filter-unseen" }
  }
  ```

### Films 🔒

#### `GET /api/films` 🔒
Retrieves the films of the currently logged‑in user. An optional query string `?filter=<filter-id>` filters the results server‑side (using one of the ids returned by `/api/filters`).
- Success (`200`): array of films.
  ```json
  [
    {
      "id": 1,
      "title": "Pulp Fiction",
      "favorite": 1,
      "watchDate": "2022-03-10",
      "rating": 5,
      "user": 1
    }
  ]
  ```

#### `GET /api/films/:id` 🔒
Returns the film whose id is `:id`, only if it belongs to the current user.
- Success (`200`): the film object.
- Error (`404`): `{ "error": "Film not found." }`.

#### `POST /api/films` 🔒
Creates a new film. The id is generated by the database; the `user` field is overwritten with the id of the logged‑in user.
- Request body:
  ```json
  { "title": "Top Gun", "favorite": 1, "watchDate": "2022-04-14", "rating": 4 }
  ```
- Success (`200`): the newly created film, with the id assigned by the DB.
- Errors: `422` on validation, `503` on DB failure.

#### `PUT /api/films/:id` 🔒
Replaces every editable property of the film whose id matches `:id`. The body must contain every field, including the same `id` (URL and body must match, otherwise `422`).
- Success (`200`): the updated film.

#### `PUT /api/films/:id/favorite` 🔒
Lightweight endpoint that updates only the `favorite` property of a film.
- Request body:
  ```json
  { "id": 6, "favorite": true }
  ```
- Success (`200`): the updated film.

#### `DELETE /api/films/:id` 🔒
Removes the specified film from the current user’s library.
- Success (`200`): `{}` (the operation is idempotent — deleting a non‑existing id still returns `200`).

> A ready‑made test file using the **REST Client** VS Code extension is included at `server/test-api.http`.

---

## 🗄 Database

The SQLite file `server/films.db` ships with the repository and contains two tables.

### Table `users`
| Column | Type        | Notes                                              |
|--------|-------------|----------------------------------------------------|
| id     | INTEGER PK  | auto-increment                                     |
| email  | TEXT NOT NULL | used as the login username                       |
| name   | TEXT        | displayed name                                     |
| hash   | TEXT NOT NULL | hex‑encoded scrypt hash of the password (length 64 bytes) |
| salt   | TEXT NOT NULL | hex‑encoded random salt                          |

### Table `films`
| Column     | Type            | Notes                                            |
|------------|-----------------|--------------------------------------------------|
| id         | INTEGER PK      | auto-increment                                   |
| title      | TEXT NOT NULL   | film title (1‑160 chars)                         |
| favorite   | INTEGER (0/1)   | boolean flag                                     |
| watchdate  | TEXT (YYYY‑MM‑DD) | nullable; the API converts it to/from `dayjs` |
| rating     | INTEGER (0–5)   | 0 means *not rated*                              |
| user       | INTEGER FK      | references `users(id)`                           |

> 💡 The DB is case‑insensitive for column names. The DAO converts the lower‑case `watchdate` returned by SQLite to the camel‑case `watchDate` expected by the front‑end before serializing to JSON.

---

## 👥 Registered Users

Below is the list of the users already provisioned in the bundled database. Their plain‑text passwords are listed here only because this is a learning exercise — **do not reuse this approach in production**. Passwords are stored in the DB exclusively as `scrypt` hashes.

| email                    | password   | name     |
|--------------------------|------------|----------|
| john.doe@polito.it       | password   | John     |
| mario.rossi@polito.it    | password   | Mario    |
| testuser@polito.it       | password   | Testuser |

If you add additional users to the database, please remember to update this table with their plain‑text passwords as well.

---

## 🧭 Front‑end Routes

The application uses **React Router v6**. The routing tree mirrors the page layouts defined in `components/PageLayout.js`.

| Route                           | Layout            | Description                                                   |
|---------------------------------|-------------------|---------------------------------------------------------------|
| `/login`                        | `LoginLayout`     | Login form. Redirects to `/` once authenticated.              |
| `/`                             | `MainLayout`      | Default view — equivalent to filter *All*.                    |
| `/filter/:filterLabel`          | `MainLayout`      | One route per filter (`filter-all`, `filter-favorite`, …).    |
| `/add`                          | `AddLayout`       | Form for creating a new film.                                 |
| `/edit/:filmId`                 | `EditLayout`      | Form pre‑filled with the data of the film whose id is `filmId`. |
| `*`                             | `NotFoundLayout`  | Catch‑all 404 page with a link back to the home.              |

> Reloading the page on a filter route correctly re‑applies that filter, because the active filter is derived from the URL parameter (`useParams`) and not from a transient component state.

---

## 🗓 Implementation Roadmap (Lab 1 + Lab 2)

The project was built incrementally over eight weeks following the official BigLab specifications.

### Lab 1 — Front‑end with React (4 weeks)
1. **Week A — Getting Started with React.** Static front‑end with React‑Bootstrap, hard‑coded array of films, no user actions.
2. **Week B — Components & State.** Decomposition into reusable functional components, identification of state & props, implementation of the four sidebar filters as visualization‑only transformations.
3. **Week C — Forms & Film Manipulation.** Add‑new‑film form (under the list) with validation, in‑line edit of *favorite* and *rating*, delete button per row.
4. **Week D — Editing & React Routes.** Migration to **React Router v6**: a dedicated route for each filter, a separate route for the add and edit forms (the same `FilmForm` component is reused), validation extended to the rating field.

### Lab 2 — Full‑Stack with Express & SQLite (4 weeks)
1. **Week A — APIs with Express.** Design and implementation of the REST API plus persistence in `films.db`. During this week every operation was performed as user `id=1`.
2. **Week B — APIs Integration (read).** The home page now retrieves the list of films from the server; clicking a sidebar filter triggers a server‑side filter call.
3. **Week C — Complete APIs Integration.** Add, update and delete now hit the back‑end. After every mutation the front‑end re‑fetches the list of films, so client and server are always aligned (mitigates the *n‑clients* problem).
4. **Week D — Multi‑user with Authentication.** Login / logout with `passport-local`, session cookie, scrypt‑hashed passwords, route protection, automatic redirect of unauthenticated users to `/login`. The logged‑in user only sees his/her own films.

---

## ✅ Validation Rules

### Film form (add / edit)
- `title` — required, 1 to 160 characters.
- `favorite` — boolean.
- `watchDate` — optional ISO‑8601 date `YYYY‑MM‑DD`; on creation, dates in the future are rejected.
- `rating` — integer in the inclusive range `[0, 5]`.
- The URL `:id` and the body `id` must coincide on `PUT /api/films/:id`.

### Login form
- `email` and `password` are mandatory.
- `email` must be properly formatted (contain a `@` and a domain part).
- The form is validated client‑side before the request is sent; on a 401 the back‑end’s error message is displayed inline.

---

## 🌱 Possible Improvements

The current `client/README.md` contains a short *Things to do* list, which is reproduced and slightly expanded here:

- Review every component and remove the remaining React warnings.
- Audit and bump the npm dependencies.
- Integrate **Swagger / OpenAPI** to document the REST API directly from the source.
- Implement a self‑service **user registration** page.
- Add an **administration panel** to manage all users and their libraries.
- Wire up the search box currently in the navigation bar.
- Write unit tests for the back‑end DAOs and integration tests for the APIs (the `App.test.js` placeholder already ships with the React template).

---

## 👤 Author

**Francesco Galazzo** — M.Sc. in Computer Engineering (Cybersecurity), Politecnico di Torino.

- GitHub: [@FrancescoGalazzo](https://github.com/FrancescoGalazzo)
- Repository: [FrancescoGalazzo/Film-Library](https://github.com/FrancescoGalazzo/Film-Library)


---

## 📄 License

This repository was produced as an academic assignment and is shared for educational purposes. Feel free to use the code as a learning reference; no warranty is provided.

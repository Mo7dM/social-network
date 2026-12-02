# Social Network

A Facebook-like social network built with Go, Next.js and SQLite: profiles, followers, posts, groups, events, real-time chat and notifications.

- [Quick start](#quick-start)
- [How to use the app](#how-to-use-the-app)
- [Your data](#your-data)
- [Troubleshooting](#troubleshooting)
- [For developers](#for-developers)

---

## Quick start

First get the code:

```bash
git clone https://github.com/Mo7dM/social-network.git
cd social-network
```

Then choose **one** of the two options.

### Option A: Docker (easiest)

You only need [Docker Desktop](https://www.docker.com/products/docker-desktop/) (or Docker with Compose). Start it, then run:

```bash
docker compose up --build
```

Open **http://localhost:3000**. Press `Ctrl+C` to stop.

### Option B: Run locally

You need:

| Tool    | Version | Note |
|---------|---------|------|
| Go      | 1.26.1 or newer | |
| Node.js | 20.9 or newer   | |
| gcc     | any recent      | Needed by the SQLite driver. On Windows, install it with [MSYS2](https://www.msys2.org/) and add it to your `PATH`. |

Open **two terminals** in the project folder.

**Terminal 1 (backend, port 8080):**

```bash
cd backend
go run ./cmd/server
```

**Terminal 2 (frontend, port 3000):**

```bash
cd frontend/social
npm install
npm run dev
```

Open **http://localhost:3000**.

No configuration is needed. The database and its tables are created automatically the first time the backend starts.

---

## How to use the app

A new installation has no accounts, so start by registering.

1. **Register** with your email, password, name and date of birth. Avatar, nickname and "about me" are optional.
2. **Log in.** A session lasts up to 24 hours.
3. **Set your profile** to public or private. Followers of a private profile need your approval.
4. **Follow people** and accept or decline the requests you receive.
5. **Create posts**, optionally with a JPEG, PNG or GIF image, and choose who can see them: public, almost private or private.
6. **Join or create groups**, invite members, post inside the group and create events (going / not going).
7. **Chat** privately or in a group, with emoji.
8. **Check notifications** for follow requests, group invitations, join requests and new events.

Tip: to try following and chat on one computer, register a second account in a private browser window.

---

## Your data

The database and uploaded images are **not** stored in Git. Never commit them: they contain personal data.

| How you run it | Database | Uploaded images |
|----------------|----------|-----------------|
| Locally        | `backend/social-network.db` | `backend/uploads/` |
| Docker         | `db-data` volume            | `uploads-data` volume |

To start again with an empty app:

- **Locally:** stop the backend, then delete `backend/social-network.db` and `backend/uploads/`.
- **Docker:** run `docker compose down -v`. This permanently deletes the Docker data.

---

## Troubleshooting

| Problem | Fix |
|---------|-----|
| `Binary was compiled with 'CGO_ENABLED=0'` | Install gcc, then run `go env -w CGO_ENABLED=1`. |
| `gcc: executable file not found` | gcc is not installed or not on your `PATH`. |
| Port 3000 or 8080 already in use | Close the other program using it. The app expects these two ports. |
| Login or pages fail to load data | Check that the backend is running, and open the app at `localhost:3000`, not `127.0.0.1:3000`. |
| Docker cannot connect to the engine | Start Docker Desktop and wait until it is ready. |

---

## For developers

### Tech stack

| Layer      | Technology |
|------------|------------|
| Backend    | Go |
| Frontend   | Next.js, React |
| Database   | SQLite |
| Real-time  | Gorilla WebSocket |
| Migrations | golang-migrate |
| Auth       | Sessions and cookies, bcrypt password hashing |

### Project structure

```
social-network/
├── backend/
│   ├── cmd/server/          # entry point (main.go)
│   └── pkg/
│       ├── db/
│       │   ├── migrations/sqlite/
│       │   └── sqlite/      # database setup
│       ├── handlers/        # HTTP requests and responses
│       ├── models/          # data structures
│       ├── repositories/    # database queries
│       ├── routes/          # URL mapping
│       └── ws/              # WebSocket connections
├── frontend/social/
│   ├── app/                 # pages
│   ├── components/
│   └── public/
└── docker-compose.yml
```

### Pages

| Route | Description |
|-------|-------------|
| `/login`, `/register` | Sign in and sign up (`/` redirects to `/login`) |
| `/feed` | Posts and comments |
| `/post` | Create a post |
| `/profile` | Your profile; `/profile?identifier=...` for someone else's |
| `/groups`, `/groups/[id]` | Browse groups and view one |
| `/chat` | Private messages |

### API routes

| Area | Routes |
|------|--------|
| Auth | `POST /api/register`, `POST /api/login`, `POST /api/logout`, `/api/session` |
| Users | `GET /api/current`, `GET /api/users`, `GET /api/profile`, `POST /api/profile/privacy` |
| Follow | `POST /api/follow/request`, `POST /api/follow/unfollow`, `GET /api/follow/status`, `GET /api/followers`, `GET /api/following` |
| Follow requests | `GET /api/follow/requests/inbox`, `POST /api/follow/requests/accept`, `POST /api/follow/requests/decline` |
| Posts | `GET /api/posts`, `GET /api/posts/user`, `POST /api/create`, `DELETE /api/posts/{id}` |
| Comments | `GET, POST /api/posts/{id}/comments` |
| Groups | `GET, POST /api/groups`, `GET, PUT, DELETE /api/groups/{id}` |
| Group members | `GET /api/groups/{id}/members`, `DELETE /api/groups/{id}/members/{membershipId}`, `DELETE /api/groups/{id}/membership` |
| Joining | `POST, DELETE /api/groups/{id}/join`, `GET /api/groups/{id}/join-requests`, `POST /api/groups/{id}/join-requests-response` |
| Invitations | `POST /api/groups/{id}/invite`, `POST /api/groups/{id}/invite-response` |
| Group content | `GET /api/groups/{id}/posts`, `GET /api/groups/{id}/chat`, `GET, POST /api/groups/{id}/events` |
| Events | `DELETE /api/events/{id}`, `POST /api/events/{id}/rsvp` |
| Messages | `GET /api/messages`, `GET /api/messages/contact`, `GET /api/messages/overview`, `POST /api/messages/read`, `GET /api/messages/unread-count` |
| Notifications | `GET /api/notifications`, `GET /api/notifications/unread-count`, `POST /api/notifications/read`, `POST /api/notifications/read-all` |
| WebSocket | `/ws` |

### Environment variables

All are optional.

| Variable | Used by | Default |
|----------|---------|---------|
| `PORT` | Backend | `8080` |
| `DB_PATH` | Backend | `backend/social-network.db` |
| `MIGRATIONS_PATH` | Backend | `backend/pkg/db/migrations/sqlite` |
| `BACKEND_URL` | Next.js rewrites | `http://localhost:8080` |

Much of the frontend calls `http://localhost:8080` directly, and the backend only accepts requests from `http://localhost:3000`. Changing ports or deploying to another host requires code changes.

### Database migrations

Migrations run automatically when the backend starts. Each one is a pair of files in `backend/pkg/db/migrations/sqlite/`: `.up.sql` applies the change and `.down.sql` reverses it.

To change the database, add a new pair with the next number:

```
000015_create_likes_table.up.sql
000015_create_likes_table.down.sql
```

To undo the latest migration, use the [golang-migrate CLI](https://github.com/golang-migrate/migrate/tree/master/cmd/migrate) (built with SQLite support):

```bash
migrate -path backend/pkg/db/migrations/sqlite -database "sqlite3://backend/social-network.db" down 1
```

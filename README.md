# Pingora

Pingora is a full-stack publishing platform with scheduled posts, threaded discussions, and author subscriptions. Its admin dashboard shows live PostgreSQL reports and lets you test database constraints without leaving changes behind.

[Portfolio](https://sudhanshpersonalportfolio.netlify.app/) · [GitHub profile](https://github.com/sudhansh81205)

## My role

I'm Sudhansh Khandelwal. I contributed to ER/EER modeling and tested application workflows and database behavior. This portfolio fork is where I maintain the local demo and the Pingora branding.

## Screenshots

### Publishing feed

Browse seeded posts by category, search for topics, and sort the feed.

![Pingora's Latest Posts feed showing three seeded articles](docs/screenshots/feed.jpg)

### Analytics dashboard

The reports expose the SQL behind metrics such as author activity, post engagement, and trending posts by category.

![Pingora Analytics showing seeded totals, the author leaderboard, and engaging posts](docs/screenshots/analytics.jpg)

### Integrity Lab

The duplicate-like scenario shows PostgreSQL rejecting a second like with SQLSTATE `23505`. The demo rolls back the transaction after the check.

![Integrity Lab showing a duplicate like rejected by PostgreSQL and rolled back](docs/screenshots/integrity-lab.jpg)

## How it works

- **Publishing.** Admins can publish immediately or schedule posts for later. Readers can like posts, reply in nested threads, and subscribe to authors.
- **Database integrity.** PostgreSQL enforces keys, foreign-key relationships, uniqueness, and check constraints. Triggers maintain update timestamps and protect the last administrator.
- **Admin approvals.** The API locks a pending request, applies the approval and role change in one transaction, and rolls back the transaction if a step fails.
- **Reporting.** SQL views and queries power the dashboard. The code uses joins, aggregations, window functions, and recursive CTEs. Redis caches selected API responses.

| Layer | Implementation |
| --- | --- |
| Front end | React, TypeScript, Vite, Tailwind CSS, TanStack Query, Zustand |
| API | Node.js, Express, node-postgres |
| Storage and caching | PostgreSQL 17, Redis 7 |
| Local deployment | Docker Compose, pgAdmin |

## Run locally

Install [Docker](https://docs.docker.com/get-docker/) with Compose and start its engine. Clone the repository and open the project directory.

```bash
git clone https://github.com/sudhansh81205/Pingora-DBMS.git
cd Pingora-DBMS
```

Copy `.env.sample` to `.env` and `server/.env.sample` to `server/.env`. In Windows Command Prompt, use the commands below. In Bash, use `cp .env.sample .env` and `cp server/.env.sample server/.env`.

```cmd
copy .env.sample .env
copy server\.env.sample server\.env
```

Choose a local `DB_PASSWORD` in the root `.env`. Use that same value in `server/.env` and set the API's Docker connection values as shown. Replace the token secret placeholder with a long random value.

```dotenv
DB_USER=postgres
DB_PASSWORD=your-local-database-password
DB_HOST=postgres
DB_PORT=5432
DB_NAME=postgres
PORT=5000
ACCESS_TOKEN_SECRET=replace-with-a-long-random-secret
CLIENT_URL=http://localhost:5173
REDIS_HOST=redis
REDIS_PORT=6379
```

Start the stack from the repository root.

```bash
docker compose up --build --wait --wait-timeout 180
docker compose ps
```

| Service | Local address |
| --- | --- |
| Pingora | [localhost:5173](http://localhost:5173/) |
| Express API | [localhost:5000](http://localhost:5000/) |
| pgAdmin | [localhost:5050](http://localhost:5050/browser/) |
| PostgreSQL from the host | `localhost:3001` |

On first startup, PostgreSQL initializes the schema, creates the views, and seeds the database. Sign in with the seeded admin account `1@1.1` and password `password123`. Open [Reports](http://localhost:5173/reports) for **Analytics** and **Integrity Lab**. In pgAdmin, select **Pingora (docker postgres)** and use the PostgreSQL password from your root `.env`.

Email and image uploads use the SMTP and Cloudinary settings in `server/.env`. The seeded sign-in and reports work with those fields blank. Run `docker compose stop` to stop the local stack and keep the database volume.

## Database and code

The schema has six core tables for users, posts, likes, comments, subscriptions, and admin requests.

| Resource | What to inspect |
| --- | --- |
| [Database design](docs/Pingora_Design_Document.pdf) | ER/EER model, relational mapping, and normalization |
| [Schema](server/schema/schema.sql) | Tables, constraints, indexes, and triggers |
| [Views](server/schema/views.sql) and [example queries](server/schema/queries_demo.sql) | Analytics queries and SQL examples |
| [Seed data](server/schema/seed.sql) | Demo users, posts, comments, and interactions |
| [Reports API](server/routes/reports.routes.js) and [admin API](server/routes/admin.routes.js) | Analytics, constraint demos, and approval transactions |
| [Client](client/src/) and [Compose setup](docker-compose.yml) | React application and the five local services |

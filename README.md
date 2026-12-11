# Campus Events Stack: Student Starter

Run the Campus Events API and PostgreSQL together with Docker Compose.

`compose.yaml` has three `TODO`s, all in the `app` service:

1. Where to build the app from.
2. Which container port to publish.
3. The hostname the app uses to reach the database.

The `db` service, health check, seed data and password file are already set up.

## What you need

- Docker Desktop with Compose v2 (`docker compose version`)
- Git, Bash and curl. On Windows, use Git Bash or WSL.

You do not need Node.js or PostgreSQL on your laptop.

## Files to read

| File | What it shows |
| --- | --- |
| `compose.yaml` | The two services |
| `src/config.js` | How the app reads `DB_HOST` and the password file |
| `db/seed.sql` | The sample events loaded on first start |

Follow the lesson for the steps. Use a dummy password only. Never run `docker compose down -v` or `docker system prune`.

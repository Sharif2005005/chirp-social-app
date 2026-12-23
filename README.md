# Chirp: social media web app

Course project for CMPS 350 Web Development Fundamentals, Qatar University, Spring 2026.

![News feed in dark mode](images/feed-dark.png)

**Live demo:** https://cmps350-project-group-10.vercel.app

People can sign up, write posts, follow each other, and like and comment on posts. A statistics page shows activity across the platform.

## Features

- Sign up, log in and log out
- News feed with posts from the people you follow
- Create posts, like and comment
- Discover, follow and unfollow users
- Profile page with an editable bio
- Statistics: averages, new users and the most liked posts
- Dark mode and a responsive layout

![Statistics page](images/statistics.png)

![Profile page](images/profile.png)

## Built with

Next.js 16, React 19, JavaScript, CSS, Prisma 7, SQLite (Turso when hosted)

## Structure

| Folder | What it holds |
|---|---|
| `app/` | Pages and shared components |
| `app/api/` | API routes for accounts, posts, likes, comments, follows and statistics |
| `repos/` | Database queries |
| `prisma/` | Database schema, migrations and the script that fills it with sample data |

## Running it

Needs [Bun](https://bun.sh).

```bash
bun install
mkdir -p prisma/db
cp example.env .env
bunx prisma migrate deploy
bun prisma/seed.mjs
bun run dev
```

Then open http://localhost:3000.

## Limitations

This was a course project, and the login is a simple demo. Passwords are stored as plain text to make testing easier, and the API does not check who is signed in. Do not use a real password. Hashed passwords and server-side sessions would be needed for real use.

## Team

Built by a team of four. My part was sign-up and login, the user profile, and the frontend: converting the pages from HTML to React and connecting them to the API.

The original team repository, with the full history, is [cmps350-project-group-10](https://github.com/Dzyreee/cmps350-project-group-10).

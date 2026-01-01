# AutoPlans Project

This project is managed with [autoplans.dev](https://autoplans.dev) for AI-assisted development.

## Project Type

**Full-Stack Web Application** - Complete web app with frontend, backend API, database, and authentication.

## Getting Started

1. Install dependencies: `pnpm install` or `npm install --legacy-peer-deps`
2. Set up environment variables (see `.env.example`)
3. Initialize database (run migrations or seed scripts)
4. Start development: `pnpm run dev --port 32100` or `npm run dev -- --port 32100`

## Tech Stack

### Frontend
- **Framework**: React.js (or Next.js if applicable)
- **Styling**: Tailwind CSS + Shadcn UI
- **Language**: TypeScript
- **State Management**: Context API / Zustand / Redux (depending on implementation)

### Backend
- **Runtime**: Node.js
- **Framework**: Express.js / Fastify (or Next.js API routes)
- **Language**: TypeScript
- **API**: RESTful / GraphQL

### Database
- **Database**: PostgreSQL / MongoDB / MySQL (check project)
- **ORM/Query Builder**: Prisma / Drizzle / Mongoose
- **Migrations**: Automatic migration system

### Authentication
- **Auth Provider**: NextAuth / Passport.js / Custom JWT
- **Session Management**: JWT / Session-based

## Project Structure

```
├── frontend/           # React frontend (if separate)
├── backend/           # API server (if separate)
├── src/              # Source code (if monorepo)
├── database/         # Database schemas and migrations
└── .autoplans/       # AutoPlans project management
```

## AI Development Workflow

1. **Read Context**: Check `.autoplans/tasks.md` for current work
2. **Follow Architecture**: Review `.autoplans/architecture.md` before changes
3. **Database Changes**: Always create migrations, never modify directly
4. **API Changes**: Update API documentation when adding endpoints
5. **Update Tasks**: Use AutoPlans tools to track progress

## Available AutoPlans Tools

- `autoplans_list_tasks` - View all tasks
- `autoplans_create_task` - Add new tasks
- `autoplans_update_task` - Update task status/details
- `autoplans_bulk_update_tasks` - Update multiple tasks at once
- `autoplans_sync_project_to_repo` - Sync project files to repository

## Environment Setup

Common environment variables:
```
# Database
DATABASE_URL=

# Authentication
JWT_SECRET=
SESSION_SECRET=
NEXTAUTH_SECRET=
NEXTAUTH_URL=

# API
API_URL=
PORT=32100

# External Services
# (Add as needed)
```

---
*This project uses AutoPlans.dev for AI-powered project management.*

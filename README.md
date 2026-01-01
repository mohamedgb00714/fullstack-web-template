# Full-Stack Web Application Template

A modern full-stack web application template with authentication, using the latest versions of popular technologies.

## 🚀 Tech Stack

### Backend
- **Express.js** 4.21+ - Fast, unopinionated web framework
- **PostgreSQL** - Robust relational database
- **Drizzle ORM** 0.36+ - TypeScript ORM
- **Argon2** - Secure password hashing
- **JWT** - JSON Web Tokens for authentication
- **Zod** - TypeScript-first schema validation

### Frontend
- **React** 18.3+ - UI library
- **Vite** 6.0+ - Lightning-fast build tool
- **React Router** 7.1+ - Client-side routing
- **Tailwind CSS** 4.0+ - Utility-first CSS framework
- **TypeScript** 5.7+ - Type-safe development

## 📋 Prerequisites

- Node.js 18+ 
- PostgreSQL 14+
- npm/yarn/pnpm

## 🛠️ Setup

### 1. Clone and Install

```bash
git clone <your-repo>
cd fullstack-web-template
npm install
```

### 2. Environment Variables

Copy `.env.example` to `.env` and configure:

```bash
cp .env.example .env
```

Update the following variables:
- `DATABASE_URL` - Your PostgreSQL connection string
- `JWT_SECRET` - A secure random string

### 3. Database Setup

Generate and run migrations:

```bash
npm run db:generate
npm run db:migrate
```

### 4. Development

Start both frontend and backend:

```bash
npm run dev
```

- Frontend: http://localhost:5173
- Backend API: http://localhost:3000

## 📁 Project Structure

```
├── server/              # Backend code
│   ├── db/             # Database schema & migrations
│   ├── routes/         # API routes
│   ├── middleware/     # Express middleware
│   └── index.ts        # Server entry point
├── src/                # Frontend code
│   ├── components/     # React components
│   ├── contexts/       # React contexts
│   ├── lib/           # Utilities
│   └── pages/         # Page components
├── drizzle.config.ts  # Drizzle ORM config
├── vite.config.ts     # Vite config
└── tailwind.config.js # Tailwind config
```

## 🔐 Authentication

The template includes a complete authentication system:

- User registration with email/password
- Login with JWT tokens
- Protected routes
- Password hashing with Argon2
- Authentication context and hooks

### API Endpoints

- `POST /api/auth/register` - Create new user
- `POST /api/auth/login` - Login user
- `GET /api/users/me` - Get current user (protected)

## 🗄️ Database

The template uses Drizzle ORM with PostgreSQL. 

### Available Commands

```bash
npm run db:generate   # Generate migrations from schema
npm run db:migrate    # Run migrations
npm run db:studio     # Open Drizzle Studio (database GUI)
```

### Schema

See `server/db/schema.ts` for the database schema definition.

## 🏗️ Building for Production

### Build

```bash
npm run build
```

### Start Production Server

```bash
npm start
```

## 📝 Scripts

- `npm run dev` - Start development (frontend + backend)
- `npm run build` - Build for production
- `npm start` - Start production server
- `npm run server:dev` - Start backend only
- `npm run client:dev` - Start frontend only
- `npm run typecheck` - Type check all files
- `npm run lint` - Lint code
- `npm run format` - Format code with Prettier

## 🔒 Security Features

- Helmet.js for security headers
- CORS configuration
- Rate limiting
- Password hashing with Argon2
- JWT token authentication
- Input validation with Zod

## 📚 Learn More

- [React Documentation](https://react.dev)
- [Vite Documentation](https://vitejs.dev)
- [Express Documentation](https://expressjs.com)
- [Drizzle ORM Documentation](https://orm.drizzle.team)
- [Tailwind CSS Documentation](https://tailwindcss.com)

## 📄 License

MIT

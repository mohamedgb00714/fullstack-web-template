# Full-Stack Web Application Architecture

## Project Overview

Complete full-stack web application with separate frontend and backend, database integration, and authentication system.

## Technology Stack

### Frontend Layer
- **Framework**: React.js / Next.js
- **TypeScript**: End-to-end type safety
- **Styling**: Tailwind CSS + Shadcn UI
- **State Management**: Context API / Zustand / Redux
- **HTTP Client**: Axios / Fetch API
- **Form Management**: React Hook Form
- **Validation**: Zod

### Backend Layer
- **Runtime**: Node.js
- **Framework**: Express.js / Fastify / Next.js API
- **TypeScript**: Type-safe backend code
- **Authentication**: JWT / Session-based
- **Validation**: Zod / Joi / Yup
- **Logging**: Winston / Pino

### Data Layer
- **Database**: PostgreSQL / MongoDB / MySQL
- **ORM**: Prisma / Drizzle / Mongoose
- **Migrations**: Automatic migration system
- **Connection Pooling**: Built-in pooling

## System Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                     Client Browser                           │
│  ┌────────────────────────────────────────────────────┐     │
│  │              React Frontend                        │     │
│  │  - Components                                      │     │
│  │  - Pages/Routes                                    │     │
│  │  - State Management                                │     │
│  │  - API Client                                      │     │
│  └────────────────────────────────────────────────────┘     │
└────────────┬────────────────────────────────────────────────┘
             │ HTTP/HTTPS
             │ REST/GraphQL API
             ▼
┌─────────────────────────────────────────────────────────────┐
│                     Backend API Server                       │
│  ┌────────────────────────────────────────────────────┐     │
│  │              API Layer                             │     │
│  │  - Routes/Controllers                              │     │
│  │  - Middleware (Auth, Validation, Logging)          │     │
│  │  - Business Logic                                  │     │
│  └────────────────────────────────────────────────────┘     │
│  ┌────────────────────────────────────────────────────┐     │
│  │              Service Layer                         │     │
│  │  - Business Logic                                  │     │
│  │  - Data Processing                                 │     │
│  │  - External API Integration                        │     │
│  └────────────────────────────────────────────────────┘     │
│  ┌────────────────────────────────────────────────────┐     │
│  │              Data Access Layer                     │     │
│  │  - ORM/Query Builder                               │     │
│  │  - Database Queries                                │     │
│  │  - Data Models                                     │     │
│  └────────────────────────────────────────────────────┘     │
└────────────┬────────────────────────────────────────────────┘
             │ Database Connection
             ▼
┌─────────────────────────────────────────────────────────────┐
│                    Database Layer                            │
│  ┌────────────────────────────────────────────────────┐     │
│  │         PostgreSQL / MongoDB / MySQL               │     │
│  │  - Tables/Collections                              │     │
│  │  - Indexes                                         │     │
│  │  - Relations                                       │     │
│  └────────────────────────────────────────────────────┘     │
└─────────────────────────────────────────────────────────────┘
```

## Folder Structure

### Monorepo Structure
```
├── frontend/                # React frontend
│   ├── src/
│   │   ├── components/     # React components
│   │   ├── pages/          # Page components
│   │   ├── hooks/          # Custom hooks
│   │   ├── lib/            # Utilities
│   │   ├── api/            # API client
│   │   └── types/          # TypeScript types
│   └── public/             # Static assets
├── backend/                # Node.js backend
│   ├── src/
│   │   ├── routes/         # API routes
│   │   ├── controllers/    # Route handlers
│   │   ├── services/       # Business logic
│   │   ├── models/         # Data models
│   │   ├── middleware/     # Middleware functions
│   │   ├── utils/          # Utilities
│   │   └── types/          # TypeScript types
│   └── tests/              # Backend tests
├── database/               # Database files
│   ├── migrations/         # Schema migrations
│   └── seeds/              # Seed data
└── .autoplans/            # AutoPlans management
```

### Integrated Structure (Next.js)
```
├── app/                    # Next.js App Router
│   ├── api/               # API routes
│   └── (routes)/          # Frontend routes
├── components/            # React components
├── lib/                   # Utilities
├── db/                    # Database schema
└── .autoplans/           # AutoPlans management
```

## API Design

### RESTful API Patterns

```typescript
// Routes Structure
GET    /api/users          # List users
GET    /api/users/:id      # Get user
POST   /api/users          # Create user
PATCH  /api/users/:id      # Update user
DELETE /api/users/:id      # Delete user

// Authentication
POST   /api/auth/register  # Register
POST   /api/auth/login     # Login
POST   /api/auth/logout    # Logout
GET    /api/auth/me        # Get current user
POST   /api/auth/refresh   # Refresh token
```

### Standard Response Format

```typescript
// Success Response
{
  success: true,
  data: { ... },
  message: "Operation successful"
}

// Error Response
{
  success: false,
  error: {
    code: "VALIDATION_ERROR",
    message: "Invalid input",
    details: [...]
  }
}

// Paginated Response
{
  success: true,
  data: [...],
  pagination: {
    page: 1,
    limit: 20,
    total: 100,
    totalPages: 5
  }
}
```

## Authentication Flow

### JWT-based Authentication

1. **Registration**: User creates account
2. **Login**: Server issues JWT access + refresh tokens
3. **Request**: Client sends JWT in Authorization header
4. **Validation**: Middleware validates token
5. **Refresh**: Client uses refresh token to get new access token

### Implementation

```typescript
// Backend Middleware
export async function authenticateToken(req, res, next) {
  const token = req.headers.authorization?.split(' ')[1];
  
  if (!token) {
    return res.status(401).json({ error: 'No token provided' });
  }
  
  try {
    const decoded = jwt.verify(token, JWT_SECRET);
    req.user = decoded;
    next();
  } catch (error) {
    return res.status(403).json({ error: 'Invalid token' });
  }
}

// Frontend API Client
const apiClient = axios.create({
  baseURL: process.env.API_URL,
});

apiClient.interceptors.request.use((config) => {
  const token = localStorage.getItem('accessToken');
  if (token) {
    config.headers.Authorization = `Bearer ${token}`;
  }
  return config;
});
```

## Database Schema Design

### Example Schema (Users & Posts)

```sql
-- Users Table
CREATE TABLE users (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  email VARCHAR(255) UNIQUE NOT NULL,
  password_hash VARCHAR(255) NOT NULL,
  name VARCHAR(255),
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW()
);

-- Posts Table
CREATE TABLE posts (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  title VARCHAR(255) NOT NULL,
  content TEXT,
  author_id UUID REFERENCES users(id) ON DELETE CASCADE,
  published BOOLEAN DEFAULT false,
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW()
);

-- Indexes
CREATE INDEX idx_posts_author ON posts(author_id);
CREATE INDEX idx_posts_published ON posts(published);
```

## Data Flow Patterns

### Frontend → Backend → Database

```typescript
// 1. Frontend Component
const createPost = async (data: PostInput) => {
  const response = await apiClient.post('/api/posts', data);
  return response.data;
};

// 2. Backend Route
app.post('/api/posts', authenticateToken, async (req, res) => {
  try {
    const validated = postSchema.parse(req.body);
    const post = await postService.create(validated, req.user.id);
    res.json({ success: true, data: post });
  } catch (error) {
    handleError(error, res);
  }
});

// 3. Service Layer
async function create(data: PostInput, authorId: string) {
  return await db.post.create({
    data: {
      ...data,
      authorId,
    },
  });
}
```

## Security Best Practices

1. **Input Validation**: Always validate/sanitize user input
2. **SQL Injection**: Use parameterized queries (ORM handles this)
3. **XSS Protection**: Sanitize output, use Content Security Policy
4. **CSRF Protection**: Use CSRF tokens for state-changing operations
5. **Rate Limiting**: Implement rate limiting on API endpoints
6. **HTTPS**: Always use HTTPS in production
7. **Environment Variables**: Never commit secrets
8. **Password Hashing**: Use bcrypt/argon2 for password hashing

## Performance Optimization

1. **Database Indexes**: Add indexes for frequently queried fields
2. **Connection Pooling**: Use database connection pooling
3. **Caching**: Implement caching (Redis) for frequently accessed data
4. **Pagination**: Always paginate large result sets
5. **Lazy Loading**: Load data only when needed
6. **CDN**: Serve static assets from CDN
7. **Compression**: Enable gzip/brotli compression

## Testing Strategy

- **Unit Tests**: Test individual functions/components
- **Integration Tests**: Test API endpoints
- **E2E Tests**: Test complete user flows
- **Database Tests**: Test with test database

## Deployment Considerations

- **Environment Variables**: Configure for each environment
- **Database Migrations**: Run migrations on deployment
- **Health Checks**: Implement health check endpoints
- **Monitoring**: Add logging and error tracking
- **Backups**: Automate database backups

---
*Architecture evolves with project needs. Update this document as the system grows.*

# Full-Stack Web Application - AI Development Instructions

## Project Context

This is a **full-stack web application** with:
- Frontend (React/Next.js)
- Backend API (Node.js/Express)
- Database (PostgreSQL/MongoDB/MySQL)
- Authentication system
- TypeScript end-to-end

## Critical Rules for AI Agents

### 1. API Development Patterns

**Always follow RESTful conventions:**

```typescript
// ✅ Correct: RESTful routes
GET    /api/users          // List users
GET    /api/users/:id      // Get specific user
POST   /api/users          // Create user
PATCH  /api/users/:id      // Update user
DELETE /api/users/:id      // Delete user

// ❌ Wrong: Non-RESTful routes
GET    /api/getAllUsers
POST   /api/createUser
POST   /api/updateUser
```

**Standard response format:**
```typescript
// Success
{
  success: true,
  data: { id: '123', name: 'John' },
  message: 'User created successfully'
}

// Error
{
  success: false,
  error: {
    code: 'VALIDATION_ERROR',
    message: 'Email is required',
    details: { field: 'email', issue: 'required' }
  }
}
```

### 2. Authentication Middleware

**Always protect routes that need authentication:**

```typescript
// ✅ Correct: Protected route
router.post('/api/posts',
  authenticateToken,  // Middleware first
  validatePost,       // Then validation
  createPost          // Then handler
);

// ✅ Correct: Public route
router.get('/api/posts', listPosts);

// ❌ Wrong: Missing auth on sensitive route
router.delete('/api/users/:id', deleteUser); // Should require auth!
```

**Authentication middleware pattern:**
```typescript
export async function authenticateToken(
  req: Request,
  res: Response,
  next: NextFunction
) {
  const authHeader = req.headers.authorization;
  const token = authHeader?.split(' ')[1];
  
  if (!token) {
    return res.status(401).json({
      success: false,
      error: { code: 'NO_TOKEN', message: 'Authentication required' }
    });
  }
  
  try {
    const decoded = jwt.verify(token, process.env.JWT_SECRET!);
    req.user = decoded;
    next();
  } catch (error) {
    return res.status(403).json({
      success: false,
      error: { code: 'INVALID_TOKEN', message: 'Invalid or expired token' }
    });
  }
}
```

### 3. Input Validation

**Always validate input using Zod or similar:**

```typescript
import { z } from 'zod';

// Define schema
const createUserSchema = z.object({
  email: z.string().email(),
  password: z.string().min(8),
  name: z.string().min(2).max(100),
});

// Use in route
router.post('/api/users', async (req, res) => {
  try {
    // Validate
    const validated = createUserSchema.parse(req.body);
    
    // Process
    const user = await userService.create(validated);
    
    res.json({ success: true, data: user });
  } catch (error) {
    if (error instanceof z.ZodError) {
      return res.status(400).json({
        success: false,
        error: {
          code: 'VALIDATION_ERROR',
          message: 'Invalid input',
          details: error.errors
        }
      });
    }
    // Handle other errors
  }
});
```

### 4. Database Operations (CRITICAL)

**Always use ORM/Query Builder, never raw SQL:**

```typescript
// ✅ Correct: Using Prisma
const user = await prisma.user.findUnique({
  where: { email: 'user@example.com' },
  include: { posts: true }
});

// ✅ Correct: Using Drizzle
const users = await db.select()
  .from(usersTable)
  .where(eq(usersTable.email, 'user@example.com'));

// ❌ Wrong: Raw SQL (SQL injection risk)
const users = await db.query(
  `SELECT * FROM users WHERE email = '${email}'`
);
```

**Always use transactions for related operations:**

```typescript
// ✅ Correct: Using transaction
const result = await prisma.$transaction(async (tx) => {
  const user = await tx.user.create({ data: userData });
  const profile = await tx.profile.create({
    data: { ...profileData, userId: user.id }
  });
  return { user, profile };
});

// ❌ Wrong: No transaction (can cause inconsistent data)
const user = await prisma.user.create({ data: userData });
const profile = await prisma.profile.create({
  data: { ...profileData, userId: user.id }
});
```

### 5. Error Handling

**Centralized error handling middleware:**

```typescript
// Error handler middleware (place last)
app.use((
  error: Error,
  req: Request,
  res: Response,
  next: NextFunction
) => {
  console.error('Error:', error);
  
  if (error instanceof z.ZodError) {
    return res.status(400).json({
      success: false,
      error: {
        code: 'VALIDATION_ERROR',
        message: 'Invalid input',
        details: error.errors
      }
    });
  }
  
  if (error.name === 'UnauthorizedError') {
    return res.status(401).json({
      success: false,
      error: { code: 'UNAUTHORIZED', message: error.message }
    });
  }
  
  // Default error
  res.status(500).json({
    success: false,
    error: {
      code: 'INTERNAL_ERROR',
      message: 'An unexpected error occurred'
    }
  });
});
```

**Use try-catch in async handlers:**

```typescript
// ✅ Correct: Wrapped in try-catch
router.get('/api/users/:id', async (req, res, next) => {
  try {
    const user = await userService.findById(req.params.id);
    if (!user) {
      return res.status(404).json({
        success: false,
        error: { code: 'NOT_FOUND', message: 'User not found' }
      });
    }
    res.json({ success: true, data: user });
  } catch (error) {
    next(error); // Pass to error middleware
  }
});
```

### 6. Frontend API Client

**Create a centralized API client:**

```typescript
// lib/api-client.ts
import axios from 'axios';

const apiClient = axios.create({
  baseURL: process.env.NEXT_PUBLIC_API_URL || 'http://localhost:3000',
});

// Add auth token to requests
apiClient.interceptors.request.use((config) => {
  const token = localStorage.getItem('accessToken');
  if (token) {
    config.headers.Authorization = `Bearer ${token}`;
  }
  return config;
});

// Handle token refresh
apiClient.interceptors.response.use(
  (response) => response,
  async (error) => {
    if (error.response?.status === 401) {
      // Try to refresh token
      const refreshToken = localStorage.getItem('refreshToken');
      if (refreshToken) {
        try {
          const { data } = await axios.post('/api/auth/refresh', {
            refreshToken
          });
          localStorage.setItem('accessToken', data.accessToken);
          // Retry original request
          return apiClient(error.config);
        } catch (refreshError) {
          // Redirect to login
          window.location.href = '/login';
        }
      }
    }
    return Promise.reject(error);
  }
);

export default apiClient;
```

**Use in components:**

```typescript
import apiClient from '@/lib/api-client';

export async function getUsers() {
  const response = await apiClient.get('/api/users');
  return response.data;
}

export async function createUser(data: CreateUserInput) {
  const response = await apiClient.post('/api/users', data);
  return response.data;
}
```

### 7. Environment Variables

**Required environment variables:**

```env
# Backend (.env)
DATABASE_URL=postgresql://user:pass@localhost:5432/mydb
JWT_SECRET=your-super-secret-jwt-key-change-this
JWT_REFRESH_SECRET=your-refresh-token-secret
PORT=3001
NODE_ENV=development

# Frontend (.env.local)
NEXT_PUBLIC_API_URL=http://localhost:3001
```

**Access in code:**

```typescript
// Backend
const jwtSecret = process.env.JWT_SECRET;
if (!jwtSecret) {
  throw new Error('JWT_SECRET is not defined');
}

// Frontend (only NEXT_PUBLIC_ variables)
const apiUrl = process.env.NEXT_PUBLIC_API_URL;
```

### 8. Database Migrations

**Always create migrations for schema changes:**

```bash
# Prisma
npx prisma migrate dev --name add_users_table

# Drizzle
npx drizzle-kit generate:pg
npx drizzle-kit push:pg

# NEVER modify the database schema directly
```

### 9. Password Security

**Always hash passwords:**

```typescript
import bcrypt from 'bcryptjs';

// ✅ Correct: Hash before saving
async function createUser(email: string, password: string) {
  const hashedPassword = await bcrypt.hash(password, 10);
  return await db.user.create({
    data: { email, password: hashedPassword }
  });
}

// ✅ Correct: Compare hashed passwords
async function verifyPassword(email: string, password: string) {
  const user = await db.user.findUnique({ where: { email } });
  if (!user) return false;
  return await bcrypt.compare(password, user.password);
}

// ❌ Wrong: Storing plaintext passwords
const user = await db.user.create({
  data: { email, password } // NEVER DO THIS!
});
```

### 10. Common Mistakes to Avoid

❌ **Don't expose sensitive data:**
```typescript
// ❌ Wrong: Returning password
res.json({ user }); // user includes password field!

// ✅ Correct: Exclude sensitive fields
const { password, ...userWithoutPassword } = user;
res.json({ data: userWithoutPassword });
```

❌ **Don't skip input validation**
❌ **Don't use raw SQL queries**
❌ **Don't store passwords in plaintext**
❌ **Don't expose detailed error messages to clients**
❌ **Don't commit environment variables**
❌ **Don't forget to handle async errors**

## AutoPlans Integration

When working on tasks:
1. Check `.autoplans/tasks.md` for current work
2. Use `autoplans_update_task` to mark progress
3. Create migrations for database changes
4. Update API documentation when adding endpoints
5. Update architecture.md when adding major features

## Development Commands

```bash
# Install dependencies
pnpm install
npm install --legacy-peer-deps

# Run development server
pnpm run dev --port 32100
npm run dev -- --port 32100

# Database operations
pnpm db:migrate      # Run migrations
pnpm db:seed         # Seed database
pnpm db:studio       # Open database GUI

# Build for production
pnpm build
npm run build

# Run tests
pnpm test
npm test
```

## Testing

**Write tests for:**
- API endpoints (integration tests)
- Business logic (unit tests)
- Authentication flows (E2E tests)
- Database operations (integration tests)

## Getting Help

- Express Docs: https://expressjs.com
- Prisma Docs: https://www.prisma.io/docs
- Next.js Docs: https://nextjs.org/docs
- TypeScript Docs: https://www.typescriptlang.org/docs

---
*Follow these instructions for optimal AI-assisted full-stack development.*

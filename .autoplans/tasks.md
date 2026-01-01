# Project Tasks

This file tracks all tasks for the Full-Stack Web Application project.

## Task Organization

Tasks are managed through AutoPlans.dev and can be viewed/updated using:
- `autoplans_list_tasks({projectId})` - List all tasks
- `autoplans_create_task({projectId, title, description, priority, type})` - Create new task
- `autoplans_update_task({taskId, status, priority, ...})` - Update existing task

## Initial Setup Tasks

### Not Started
- [ ] Configure environment variables
- [ ] Set up database connection
- [ ] Run database migrations
- [ ] Set up authentication system
- [ ] Configure CORS for API
- [ ] Add API documentation (Swagger/OpenAPI)
- [ ] Set up error handling middleware
- [ ] Configure logging system
- [ ] Add input validation
- [ ] Set up testing framework

### Frontend Tasks
- [ ] Create authentication UI (login, register, logout)
- [ ] Implement protected routes
- [ ] Add form validation
- [ ] Create reusable components
- [ ] Implement responsive design
- [ ] Add loading states and error handling

### Backend Tasks
- [ ] Implement user authentication endpoints
- [ ] Create CRUD endpoints for main entities
- [ ] Add authorization middleware
- [ ] Implement rate limiting
- [ ] Add request validation
- [ ] Set up database indexes

### Database Tasks
- [ ] Design database schema
- [ ] Create initial migrations
- [ ] Seed sample data
- [ ] Set up database backups
- [ ] Configure connection pooling

### Template Setup Complete
- [x] Full-stack project initialized
- [x] TypeScript configured
- [x] Tailwind CSS setup
- [x] Base folder structure created

## Development Guidelines

### Backend Development
- **Always validate input**: Use validation library (Zod, Yup, Joi)
- **Use middleware**: Authentication, error handling, logging
- **Return consistent responses**: Standard JSON format
- **Handle errors properly**: Try-catch blocks, error middleware

### Frontend Development
- **Component organization**: Separate UI, logic, and data fetching
- **Type safety**: Define TypeScript interfaces for API responses
- **Error handling**: Show user-friendly error messages
- **Loading states**: Always show loading indicators

### Database Management
- **Use migrations**: Never modify database schema directly
- **Test migrations**: Always test rollback
- **Index properly**: Add indexes for query performance
- **Backup regularly**: Automate database backups

### Task Management
When creating tasks:
- Use descriptive titles
- Include acceptance criteria
- Set priority: `low`, `medium`, `high`, or `critical`
- Choose type: `coding`, `design`, `documentation`, `testing`, or `other`

## Subtasks

Individual task subtasks are stored in `.autoplans/tasks/{task-id}.md`

---
*Last Updated: Auto-generated on project creation*

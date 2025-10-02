# NestJS TypeORM SQLite Bootstrap

A NestJS application with TypeORM and SQLite database, featuring a simple User entity with CRUD operations.

## Features

- 🚀 NestJS framework
- 🗄️ TypeORM with SQLite database
- 🔧 Environment configuration with .env
- ✅ Input validation with class-validator
- 🏗️ Clean architecture with modules, services, and controllers
- 🔄 Full CRUD operations for User entity

## Installation

```bash
# Install dependencies
yarn install
```

## Configuration

The application uses environment variables defined in `.env`:

```env
# Database Configuration
DB_TYPE=sqlite
DB_DATABASE=database.sqlite

# Application Configuration
PORT=3000
NODE_ENV=development
```

## Running the Application

```bash
# Development mode
yarn start:dev

# Production mode
yarn build
yarn start:prod

# Debug mode
yarn start:debug
```

## User Entity

The User entity includes the following fields:

- `id` (Primary Key, auto-generated)
- `email` (Unique, required)
- `firstName` (Required, min 2 characters)
- `lastName` (Required, min 2 characters)
- `age` (Optional, number)
- `isActive` (Boolean, default: true)
- `createdAt` (Auto-generated timestamp)
- `updatedAt` (Auto-generated timestamp)

## API Endpoints

### Users

- `GET /users` - Get all users
- `GET /users/:id` - Get user by ID
- `POST /users` - Create new user
- `PATCH /users/:id` - Update user
- `DELETE /users/:id` - Delete user

### Example API Usage

**Create a user:**
```bash
curl -X POST http://localhost:3000/users \
  -H "Content-Type: application/json" \
  -d '{
    "email": "john.doe@example.com",
    "firstName": "John",
    "lastName": "Doe",
    "age": 30
  }'
```

**Get all users:**
```bash
curl http://localhost:3000/users
```

**Get user by ID:**
```bash
curl http://localhost:3000/users/1
```

**Update user:**
```bash
curl -X PATCH http://localhost:3000/users/1 \
  -H "Content-Type: application/json" \
  -d '{
    "age": 31
  }'
```

**Delete user:**
```bash
curl -X DELETE http://localhost:3000/users/1
```

## Project Structure

```
src/
├── app.module.ts          # Root application module
├── main.ts               # Application entry point
└── users/
    ├── users.module.ts   # Users module
    ├── users.service.ts  # Users business logic
    ├── users.controller.ts # Users HTTP controller
    ├── dto/
    │   ├── create-user.dto.ts
    │   └── update-user.dto.ts
    └── entities/
        └── user.entity.ts # User TypeORM entity
```

## Development

The application includes:

- TypeScript configuration
- TypeORM with automatic synchronization (development only)
- Global validation pipes
- Environment-based configuration
- SQLite database file (`database.sqlite`)

## Notes

- The SQLite database file will be created automatically when the application starts
- TypeORM synchronization is enabled for development (set to `true` in app.module.ts)
- For production, consider using migrations instead of synchronization

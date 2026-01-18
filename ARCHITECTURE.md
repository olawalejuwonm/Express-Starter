# Express-Starter Architecture Documentation

> 📊 **Visual Diagrams**: See [architecture-diagrams.txt](./docs/architecture-diagrams.txt) for detailed ASCII diagrams of the system architecture, request flow, and security layers.

## Table of Contents
1. [Overview](#overview)
2. [Architectural Pattern](#architectural-pattern)
3. [Project Structure](#project-structure)
4. [Technology Stack](#technology-stack)
5. [Core Architectural Layers](#core-architectural-layers)
6. [Request Lifecycle](#request-lifecycle)
7. [Key Design Patterns](#key-design-patterns)
8. [Code Generation System](#code-generation-system)
9. [Security Architecture](#security-architecture)
10. [Data Flow](#data-flow)
11. [API Documentation](#api-documentation)

---

## Overview

Express-Starter is a robust, production-ready Express.js API starter template built with TypeScript. It follows a **Domain-Driven Design (DDD)** approach with a **feature-based architecture**, providing a scalable foundation for building RESTful APIs.

### Key Characteristics
- **Language**: TypeScript for type safety and better developer experience
- **Runtime**: Node.js with Express.js framework
- **Database**: MongoDB with Mongoose ODM
- **Architecture Style**: Domain-Driven Design (DDD) with layered architecture
- **Module Organization**: Feature-based (vertical slices)

---

## Architectural Pattern

### Domain-Driven Design (DDD)
The application follows DDD principles, organizing code around business domains rather than technical concerns. Each feature represents a bounded context with its own models, services, controllers, and business logic.

### Layered Architecture
```
┌─────────────────────────────────────────┐
│         Presentation Layer              │
│   (Controllers, Routes, Middleware)     │
├─────────────────────────────────────────┤
│         Application Layer               │
│     (DTOs, Guards, Validators)          │
├─────────────────────────────────────────┤
│          Domain Layer                   │
│  (Services, Business Logic, Schemas)    │
├─────────────────────────────────────────┤
│        Infrastructure Layer             │
│  (Database, External Services, Utils)   │
└─────────────────────────────────────────┘
```

### Feature-Based Organization
Instead of grouping files by technical type (all controllers together, all services together), the codebase groups them by feature/domain:

```
features/
├── auth/
│   ├── controller.ts    # HTTP handlers
│   ├── service.ts       # Business logic
│   ├── schema.ts        # Data models
│   ├── dto.ts          # Data transfer objects
│   └── guard.ts        # Authorization rules
├── user/
│   └── [same structure]
└── file/
    └── [same structure]
```

---

## Project Structure

```
Express-Starter/
├── src/
│   ├── bin/
│   │   └── www.ts                    # Application entry point
│   │
│   ├── config/
│   │   ├── connectDb.ts              # Database configuration
│   │   ├── backup.ts                 # Database backup utilities
│   │   └── seeders/                  # Database seeders
│   │
│   ├── features/                     # Domain features (bounded contexts)
│   │   ├── auth/                     # Authentication domain
│   │   │   ├── controller.ts         # Route handlers
│   │   │   ├── service.ts            # Business logic
│   │   │   ├── dto.ts                # Request/response schemas
│   │   │   └── guard.ts              # Authorization guards
│   │   ├── user/                     # User management domain
│   │   │   ├── controller.ts
│   │   │   ├── service.ts
│   │   │   ├── schema.ts             # Mongoose schema
│   │   │   ├── dto.ts
│   │   │   └── guard.ts
│   │   └── file/                     # File management domain
│   │
│   ├── routes/
│   │   ├── v1.ts                     # API v1 route aggregator
│   │   ├── generator.ts              # Generic CRUD routes
│   │   └── settings.ts               # Settings routes
│   │
│   ├── middlewares/
│   │   ├── authentication.ts         # JWT authentication
│   │   ├── validate.ts               # DTO validation
│   │   ├── validators.ts             # Validation rules
│   │   ├── errorHandler.ts           # Global error handling
│   │   └── upload.ts                 # File upload handling
│   │
│   ├── models/                       # Shared data models
│   │   ├── index.ts
│   │   ├── userPermission.ts
│   │   ├── role.model.ts
│   │   ├── permissionModel.ts
│   │   ├── notification.model.ts
│   │   └── [other models]
│   │
│   ├── services/                     # Infrastructure services
│   │   ├── fileUpload.ts             # Cloudinary integration
│   │   ├── mailService.ts            # Email service
│   │   ├── notification.ts           # Novu notifications
│   │   ├── google.ts                 # Google OAuth
│   │   └── linkedin.ts               # LinkedIn integration
│   │
│   ├── utilities/                    # Shared utilities
│   │   ├── response.ts               # Standardized API responses
│   │   ├── query.ts                  # Database query helpers
│   │   ├── jwt.ts                    # JWT utilities
│   │   ├── token.ts                  # Token management
│   │   ├── permission.ts             # Permission helpers
│   │   └── templates/                # Code generation templates
│   │
│   ├── guards/                       # Authorization guards
│   │   └── index.ts
│   │
│   ├── swagger/                      # API documentation
│   │   └── definition.ts             # Swagger/OpenAPI config
│   │
│   ├── logger/                       # Logging infrastructure
│   │   └── index.ts                  # Pino logger setup
│   │
│   ├── mongoose-docs/                # Mongoose schema docs generator
│   │   └── src/
│   │
│   ├── controllers/                  # Legacy/shared controllers
│   │   ├── generators/
│   │   └── settingsController.ts
│   │
│   ├── environment.ts                # Environment configuration
│   └── index.ts                      # Express app configuration
│
├── plop-templates/                   # Code generation templates
│   ├── controller.hbs
│   ├── model.hbs
│   ├── route.hbs
│   └── dgcss/                        # Feature generator templates
│
├── public/                           # Static assets
├── scripts/                          # Utility scripts
├── package.json
├── tsconfig.json
├── plopfile.js                       # Code generator config
└── .env.example
```

---

## Technology Stack

### Core Technologies
- **Runtime**: Node.js
- **Framework**: Express.js 4.18.x
- **Language**: TypeScript 5.3.x
- **Database**: MongoDB with Mongoose 8.1.x
- **ORM Pattern**: Typegoose (TypeScript decorators for Mongoose)

### Key Libraries

#### Security & Authentication
- `helmet` - Security headers
- `cors` - Cross-origin resource sharing
- `jsonwebtoken` - JWT authentication
- `passport` - Authentication middleware
- `passport-local-mongoose` - Local authentication strategy

#### Validation & Data Handling
- `class-validator` - DTO validation
- `express-validator` - Request validation
- `mongoose-id-validator2` - MongoDB ID validation

#### File Handling
- `multer` - File upload middleware
- `cloudinary` - Cloud storage integration
- `datauri` - Data URI conversion

#### External Services
- `@novu/node` - Notification service
- `nodemailer` - Email sending
- `google-auth-library` - Google OAuth
- `axios` - HTTP client

#### Developer Experience
- `ts-node` - TypeScript execution
- `nodemon` - Development auto-reload
- `morgan` & `morgan-body` - HTTP logging
- `pino` - Structured logging
- `swagger-jsdoc` & `swagger-ui-express` - API documentation

#### Code Generation
- `plop` (via plopfile.js) - Boilerplate code generator
- `express-list-endpoints` - Endpoint discovery

---

## Core Architectural Layers

### 1. Presentation Layer (Controllers & Routes)

**Purpose**: Handle HTTP requests and responses, route management

**Components**:
- **Controllers**: Process incoming requests, validate input, call services, format responses
- **Routes**: Define API endpoints and map them to controllers
- **Middleware**: Cross-cutting concerns (auth, validation, logging, error handling)

**Example** (`features/user/controller.ts`):
```typescript
router.get('/', async (req: Request, res: Response) => {
  const perm = throwPermIfError(await canFetchProfile(req));
  const data = throwIfError(
    await UserService.fetchUsers(req.query, {...perm.query})
  );
  return response(res, data.statusCode, data.message, data.data);
});
```

**Responsibilities**:
- HTTP request/response handling
- Input validation via DTOs
- Authorization via guards
- Delegating business logic to services
- Response formatting

### 2. Application Layer (DTOs, Guards, Validators)

**Purpose**: Application-specific logic, validation, and security

**Components**:

#### DTOs (Data Transfer Objects)
- Define request/response data structures
- Use `class-validator` decorators for validation
- Type-safe data contracts between layers

**Example** (`features/user/dto.ts`):
```typescript
export class UpdateUserDto {
  @IsOptional()
  @IsString()
  firstName?: string;
  
  @IsOptional()
  @IsEmail()
  email?: string;
}
```

#### Guards
- Authorization logic (who can access what)
- Return permission objects with query filters
- Feature-specific access control

**Example** (`features/user/guard.ts`):
```typescript
export const canFetchProfile = async (req: Request): Promise<PermType> => {
  await authenticateCheck(req);
  return {
    auth: true,
    message: 'Can fetch User',
    query: { _id: req.user._id }  // Scope data access
  };
};
```

#### Validators
- Request validation middleware
- Express-validator integration
- Schema validation

### 3. Domain Layer (Services & Schemas)

**Purpose**: Business logic and domain models

**Components**:

#### Services
- Encapsulate business logic
- Database operations
- Domain-specific operations
- Return standardized responses

**Example** (`features/user/service.ts`):
```typescript
export default class UserService {
  static async fetchUsers(
    queries: any,
    conditions?: any
  ): Promise<serviceResponseType<QueryReturn<User>>> {
    const profile = await find(UserMod, queries, conditions);
    return serviceSuccess(profile, 'User fetched successfully');
  }
}
```

**Service Pattern**:
- Static methods for operations
- Consistent error handling
- Standardized response format: `{ statusCode, message, data }`
- Uses utility functions for common operations

#### Schemas (Domain Models)
- Define data structure using Typegoose decorators
- Business rules and constraints
- Mongoose plugins for enhanced functionality

**Example** (`features/user/schema.ts`):
```typescript
@plugin(idValidator)
@plugin(passportLocalMongoose, {...options})
@modelOptions({...})
export class User {
  @prop({ required: true })
  public firstName!: string;
  
  @prop({ required: true, unique: true })
  public email!: string;
  
  @prop({ enum: UserTypes, default: UserTypes.INDIVIDUAL })
  public userType!: UserTypes;
}
```

**Key Features**:
- TypeScript decorators for schema definition
- Plugin system (passport-local-mongoose, id-validator)
- Enums for constrained values
- Automatic timestamps
- Virtual properties and methods

### 4. Infrastructure Layer

**Purpose**: External systems, database, utilities

**Components**:

#### Database Configuration
- MongoDB connection management
- Connection pooling
- Error handling

#### External Services
- File upload (Cloudinary)
- Email service (Nodemailer)
- Notification service (Novu)
- OAuth providers (Google, LinkedIn)

#### Utilities
- Response standardization
- JWT utilities
- Query builders
- Logging

---

## Request Lifecycle

### Complete Request Flow

```
1. HTTP Request
   ↓
2. Express Middleware Stack
   ├─→ CORS handling (cors)
   ├─→ Security headers (helmet)
   ├─→ Body parsing (express.json)
   ├─→ Request logging (morgan, morgan-body)
   └─→ File upload handling (multer) [if applicable]
   ↓
3. Route Matching
   └─→ /api/v1/* routes
   ↓
4. Feature Controller
   ├─→ DTO Validation (class-validator)
   ├─→ Authentication Check (JWT middleware)
   └─→ Authorization Guard (feature-specific)
   ↓
5. Service Layer
   ├─→ Business logic execution
   ├─→ Database operations (Mongoose)
   └─→ External service calls [if needed]
   ↓
6. Response Formation
   ├─→ Standardized response format
   └─→ Status code + message + data
   ↓
7. HTTP Response
   ↓
8. Error Handling [if error occurs at any step]
   └─→ Global error handler (errorHandler.ts)
       ├─→ Mongoose validation errors
       ├─→ Authentication errors
       ├─→ Business logic errors
       └─→ Unexpected errors
```

### Detailed Lifecycle Example: User Profile Update

```
1. Client Request
   POST /api/v1/user
   Headers: { Authorization: "Bearer <token>" }
   Body: { firstName: "John", lastName: "Doe" }

2. Middleware Stack
   ├─→ CORS: Allow cross-origin request
   ├─→ Helmet: Set security headers
   ├─→ express.json(): Parse JSON body
   └─→ morgan: Log request

3. Route Handler (/api/v1/user → user/controller.ts)
   router.put('/', async (req, res) => {
   
4. Authorization Guard
   const perm = throwPermIfError(await canFetchProfile(req));
   ├─→ authenticateCheck(req): Verify JWT token
   ├─→ Decode token, fetch user from DB
   └─→ Return permission with query filter: { _id: req.user._id }

5. DTO Validation
   const payload = validateDTO(UpdateUserDto, req.body);
   └─→ Validate using class-validator decorators

6. Service Call
   const data = throwIfError(
     await UserService.updateOne({...perm.query}, payload)
   );
   ├─→ Find user by query filter
   ├─→ Update user document
   └─→ Return standardized response

7. Response
   return response(res, data.statusCode, data.message, data.data);
   └─→ Format: { statusCode: 200, message: "...", data: {...} }

8. Error Handling (if any step fails)
   └─→ errorHandler catches and formats error response
```

---

## Key Design Patterns

### 1. Repository Pattern (via Services)
Services act as repositories, abstracting database access:

```typescript
// Service provides clean interface to data access
UserService.fetchUsers(query, conditions)
UserService.updateOne(conditions, payload)
UserService.deleteOne(conditions)
```

### 2. Guard Pattern (Authorization)
Guards encapsulate authorization logic:

```typescript
// Guard returns permission object with query scope
const canFetchProfile = async (req: Request): Promise<PermType> => {
  await authenticateCheck(req);
  return {
    auth: true,
    query: { _id: req.user._id }  // Row-level security
  };
};
```

**Benefits**:
- Reusable authorization logic
- Query-level data scoping
- Clear permission boundaries
- Easy to test

### 3. DTO Pattern (Data Transfer Objects)
Type-safe data contracts with validation:

```typescript
class UpdateUserDto {
  @IsOptional()
  @IsString()
  firstName?: string;
}

// Usage with validation
const payload = validateDTO(UpdateUserDto, req.body);
```

### 4. Middleware Chain Pattern
Composable request processing:

```typescript
router.post('/:_type',
  multerUpload.any(),        // File upload
  authenticate,               // Authentication
  validateDTO,                // Validation
  DataController.create       // Handler
);
```

### 5. Plugin Pattern (Mongoose)
Extend models with reusable functionality:

```typescript
@plugin(idValidator)                    // Validate referenced IDs
@plugin(passportLocalMongoose, {...})  // Add authentication methods
export class User { ... }
```

### 6. Service Layer Pattern
Encapsulate business logic:

```typescript
export default class UserService {
  static Model = UserModel;
  
  static async fetchUsers(...): Promise<serviceResponseType> {
    // Business logic here
    return serviceSuccess(data, message);
  }
}
```

### 7. Factory Pattern (Code Generation)
Generate boilerplate code from templates:

```bash
# Generate new feature with controller, service, model, route
npm run plop gcsm
```

### 8. Decorator Pattern (Typegoose)
Enhance classes with metadata:

```typescript
@modelOptions({ schemaOptions: { timestamps: true } })
export class User {
  @prop({ required: true })
  public firstName!: string;
}
```

---

## Code Generation System

### Purpose
Accelerate development by generating consistent boilerplate code for new features.

### Technology: Plop.js
Configuration in `plopfile.js` with Handlebars templates in `plop-templates/`.

### Available Generators

#### 1. RCM Generator (Route-Controller-Model)
```bash
npm run plop rcm
```

Generates:
- `src/routes/{name}.ts` - Route definitions
- `src/controllers/{name}Controller.ts` - Request handlers
- `src/models/{name}Model.ts` - Mongoose model

#### 2. GCSM Generator (Guard-Controller-Service-Model)
```bash
npm run plop gcsm
```

Generates complete feature structure:
- `src/features/{name}/controller.ts` - HTTP handlers
- `src/features/{name}/service.ts` - Business logic
- `src/features/{name}/schema.ts` - Domain model
- `src/features/{name}/dto.ts` - Data transfer objects
- `src/features/{name}/guard.ts` - Authorization rules

### Template System

Templates use Handlebars with custom helpers:

```javascript
// plopfile.js helpers
plop.setHelper('fcapitalize', str => str.charAt(0).toUpperCase() + str.slice(1));
plop.setHelper('flowercase', str => str.charAt(0).toLowerCase() + str.slice(1));
plop.setHelper('startcase', str => /* convert to Start Case */);
```

**Example Template** (`plop-templates/dgcss/controller.hbs`):
```handlebars
import express, { Request, Response } from 'express';
import { can{{fcapitalize name}} } from './guard';
import {{fcapitalize name}}Service from './service';

const router = express.Router();

router.get('/', async (req: Request, res: Response) => {
  const perm = throwPermIfError(await can{{fcapitalize name}}(req));
  const data = throwIfError(
    await {{fcapitalize name}}Service.fetchMany(req.query, {...perm.query})
  );
  return response(res, data.statusCode, data.message, data.data);
});

export default router;
```

### Benefits
- **Consistency**: All features follow same structure
- **Speed**: Generate complete feature in seconds
- **Best Practices**: Templates encode architectural patterns
- **Type Safety**: Generated TypeScript code
- **Maintainability**: Update templates to change all future code

---

## Security Architecture

### Multi-Layer Security Approach

```
┌─────────────────────────────────────────┐
│     Transport Security (HTTPS)          │
├─────────────────────────────────────────┤
│     HTTP Security Headers (Helmet)      │
├─────────────────────────────────────────┤
│     CORS Protection                     │
├─────────────────────────────────────────┤
│     Authentication (JWT)                │
├─────────────────────────────────────────┤
│     Authorization (Guards)              │
├─────────────────────────────────────────┤
│     Input Validation (DTOs)             │
├─────────────────────────────────────────┤
│     Data Validation (Mongoose)          │
└─────────────────────────────────────────┘
```

### Security Components

#### 1. HTTP Security (Helmet)
```typescript
app.use(helmet()); // Security headers
```
Sets security headers:
- X-Content-Type-Options
- X-Frame-Options
- Strict-Transport-Security
- X-XSS-Protection

#### 2. Authentication (JWT)
```typescript
// JWT token creation
signJWT(payload, secret, expiresIn)

// Token verification
decodeJWT(token, secret)

// Middleware
authenticate(req, res, next)
```

**Flow**:
1. User logs in with credentials
2. Server verifies credentials (passport-local-mongoose)
3. Server generates JWT token
4. Client includes token in Authorization header
5. Server verifies token on protected routes

#### 3. Authorization (Guards)
```typescript
// Feature-based authorization
export const canUpdateUser = async (req: Request): Promise<PermType> => {
  await checkUserTypesService(req, ['super', 'admin']);
  return {
    auth: true,
    query: { /* scope filter */ }
  };
};
```

**Types**:
- **Role-based**: Check user type (super, admin, individual, etc.)
- **Resource-based**: Scope queries to user's own resources
- **Permission-based**: Check specific permissions

#### 4. Input Validation
- **DTO Validation**: class-validator decorators
- **Request Validation**: express-validator
- **Type Safety**: TypeScript compile-time checks

#### 5. Database Security
- **ID Validation**: mongoose-id-validator2
- **Query Scoping**: Guards inject query filters
- **Schema Validation**: Mongoose validators

---

## Data Flow

### Read Operation Flow
```
Client Request
    ↓
[Authentication Middleware]
    ↓ (JWT verified)
[Authorization Guard]
    ↓ (permissions checked, query scope created)
[Service Layer]
    ↓
[Utility Query Builder]
    ↓
[Mongoose Model]
    ↓
[MongoDB]
    ↓ (data retrieved)
[Service Response Formatter]
    ↓
[Controller Response Handler]
    ↓
Client Response (JSON)
```

### Write Operation Flow
```
Client Request (with payload)
    ↓
[Body Parser Middleware]
    ↓
[Authentication Middleware]
    ↓ (JWT verified)
[DTO Validation]
    ↓ (payload validated)
[Authorization Guard]
    ↓ (permissions checked)
[Service Layer]
    ↓ (business logic)
[Mongoose Model]
    ↓
[MongoDB]
    ↓ (data saved)
[Service Response Formatter]
    ↓
[Controller Response Handler]
    ↓
Client Response (JSON)
```

### Error Flow
```
Error occurs anywhere in request flow
    ↓
[Thrown or returned error]
    ↓
[express-async-errors catches async errors]
    ↓
[Global Error Handler Middleware]
    ↓
[Error Type Detection]
    ├─→ Mongoose Validation Error
    ├─→ Authentication Error
    ├─→ Authorization Error
    ├─→ DTO Validation Error
    ├─→ Business Logic Error
    └─→ Unknown Error
    ↓
[Error Formatter]
    ↓
[Standardized Error Response]
    ↓
Client Response (JSON with error)
```

---

## API Documentation

### Swagger/OpenAPI Integration

The application auto-generates API documentation using Swagger.

#### Access Points
- **Development**: `http://localhost:PORT/swagger`
- **Production**: `http://localhost:PORT/swagger-prod`
- **Endpoints List**: `/endpoints` or `/endpoints-prod`
- **OpenAPI Spec**: `/swagger.json`

#### Implementation

**Configuration** (`src/swagger/definition.ts`):
```typescript
import swaggerJSDoc from 'swagger-jsdoc';

const swaggerSpec = swaggerJSDoc({
  definition: {
    openapi: '3.0.0',
    info: {
      title: 'Express Starter API',
      version: version,
    },
    servers: [
      { url: '/api/v1', description: 'API v1' }
    ]
  },
  apis: ['./src/routes/*.ts', './src/features/*/controller.ts']
});
```

**Auto-Discovery**:
- Uses `express-list-endpoints` to discover all routes
- Generates endpoint documentation automatically
- Scans DTOs to create request/response schemas

**Features**:
- Interactive API testing (Try it out)
- Authentication support (Bearer token)
- Request/response examples
- Schema definitions from DTOs
- Endpoint filtering and search
- Request duration display

### Mongoose Documentation

**Custom Documentation Generator** (`src/mongoose-docs/`):
- Generates HTML documentation for Mongoose schemas
- Output: `/public/docs/`
- Access: `http://localhost:PORT/static/docs/`

### Health Check Endpoint

```typescript
GET /health

Response:
{
  "status": "ok",
  "message": "Server is running",
  "database": {
    "status": "connected"
  },
  "ip": {
    "ipv4": "192.168.1.1",
    "ipv6": "fe80::..."
  },
  "documentationUrl": "/static/docs/"
}
```

---

## Best Practices Enforced

### 1. Type Safety
- Full TypeScript coverage
- Strict mode enabled
- Interface-driven development

### 2. Error Handling
- `express-async-errors` for automatic async error handling
- Global error handler with type-specific handling
- Standardized error responses

### 3. Code Organization
- Feature-based structure
- Clear separation of concerns
- Single Responsibility Principle

### 4. Security
- JWT authentication
- Role-based authorization
- Input validation at multiple layers
- Security headers (Helmet)

### 5. Logging
- Structured logging (Pino)
- Request/response logging (Morgan)
- Error logging
- Timezone support

### 6. Development Experience
- Hot reload (Nodemon)
- Code generation (Plop)
- TypeScript for IDE support
- Consistent coding patterns

### 7. API Design
- RESTful conventions
- Versioned APIs (/api/v1)
- Standardized responses
- Comprehensive documentation

---

## Scalability Considerations

### Horizontal Scalability
- Stateless architecture (JWT tokens, no sessions)
- MongoDB for distributed data
- No in-memory state (except connection pools)

### Vertical Features
- Feature-based organization allows independent development
- Bounded contexts reduce coupling
- Shared utilities for common concerns

### Performance
- Query optimization utilities
- Pagination support
- Selective field projection
- Database indexing via Mongoose

### Maintainability
- Code generation reduces boilerplate
- Consistent patterns across features
- Clear architectural boundaries
- Type safety reduces runtime errors

---

## Conclusion

Express-Starter implements a robust, scalable architecture based on:

1. **Domain-Driven Design**: Features organized by business domain
2. **Layered Architecture**: Clear separation of concerns
3. **Security-First**: Multiple layers of protection
4. **Type Safety**: Full TypeScript implementation
5. **Developer Experience**: Code generation, hot reload, comprehensive tooling
6. **Production Ready**: Error handling, logging, monitoring, documentation

This architecture provides a solid foundation for building enterprise-grade RESTful APIs while maintaining developer productivity and code quality.

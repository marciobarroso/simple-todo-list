# System Architecture - Simple Todo-List App

**Document Version:** 1.0  
**Date:** October 3, 2025  
**Architecture Lead:** [Architecture Lead Name]  
**Engineering Lead:** [Engineering Lead Name]  
**Product Manager:** [PM Name]  

---

## 1. Executive Summary

This document defines the comprehensive system architecture for the Simple Todo-List App, a radically simple task management application optimized for ultra-fast task creation and satisfying completion experiences. The architecture prioritizes simplicity, performance, and scalability while supporting the core user journey of creating, managing, and completing tasks with minimal friction.

### 1.1 Architectural Principles

- **Simplicity First:** Architecture mirrors product philosophy - simple, focused, and efficient
- **Performance Optimized:** Sub-second response times for all core operations
- **Mobile-First:** Optimized for mobile devices with responsive web design
- **Scalable Foundation:** Designed to handle 10,000+ concurrent users
- **Developer Experience:** Clear separation of concerns and maintainable codebase

### 1.2 Key Architectural Decisions

- **Frontend:** React 18+ with TypeScript for type safety and modern features
- **Backend:** Node.js with Express.js for rapid development and JavaScript ecosystem consistency
- **Database:** PostgreSQL for ACID compliance and structured data relationships
- **Deployment:** Cloud-native architecture with Vercel (frontend) and Railway (backend)
- **Real-time:** WebSocket connections for live updates and notifications

---

## 2. System Overview

### 2.1 High-Level Architecture

```mermaid
graph TB
    subgraph "Client Layer"
        WEB[Web App - React]
        PWA[Progressive Web App]
    end
    
    subgraph "CDN & Edge"
        CDN[Vercel Edge Network]
        CACHE[Edge Caching]
    end
    
    subgraph "Application Layer"
        API[REST API - Express.js]
        WS[WebSocket Server]
        AUTH[Authentication Service]
    end
    
    subgraph "Data Layer"
        DB[(PostgreSQL Database)]
        REDIS[(Redis Cache)]
        STORAGE[File Storage]
    end
    
    subgraph "External Services"
        PUSH[Push Notification Service]
        ANALYTICS[Analytics Service]
        MONITORING[Monitoring & Logging]
    end
    
    WEB --> CDN
    PWA --> CDN
    CDN --> API
    CDN --> WS
    API --> AUTH
    API --> DB
    API --> REDIS
    WS --> DB
    API --> PUSH
    API --> ANALYTICS
    API --> MONITORING
```

### 2.2 Core Components

#### 2.2.1 Frontend Application
- **React SPA:** Single-page application with client-side routing
- **TypeScript:** Type-safe development with compile-time error checking
- **State Management:** React Context + useReducer for global state
- **UI Framework:** Tailwind CSS for rapid, consistent styling
- **Animation Engine:** Framer Motion for fireworks and micro-interactions

#### 2.2.2 Backend Services
- **REST API:** Express.js server handling CRUD operations
- **WebSocket Server:** Real-time updates for task changes
- **Authentication Service:** JWT-based auth with refresh token rotation
- **Notification Service:** Push notification scheduling and delivery

#### 2.2.3 Data Storage
- **Primary Database:** PostgreSQL for structured task and user data
- **Caching Layer:** Redis for session storage and frequently accessed data
- **File Storage:** Local storage with cloud backup for user assets

---

## 3. Technology Stack

### 3.1 Frontend Stack

#### 3.1.1 Core Framework
```json
{
  "framework": "React 18.2+",
  "language": "TypeScript 5.0+",
  "bundler": "Vite 4.0+",
  "routing": "React Router 6.0+",
  "state": "React Context + useReducer"
}
```

**Justification:**
- **React 18:** Concurrent features, automatic batching, and excellent ecosystem
- **TypeScript:** Type safety reduces bugs and improves developer experience
- **Vite:** Fast development server and optimized production builds
- **React Router:** Standard routing solution with code splitting support

#### 3.1.2 UI and Styling
```json
{
  "styling": "Tailwind CSS 3.0+",
  "components": "Headless UI",
  "animations": "Framer Motion 10.0+",
  "icons": "Heroicons",
  "forms": "React Hook Form"
}
```

**Justification:**
- **Tailwind CSS:** Utility-first approach enables rapid development and consistent design
- **Headless UI:** Accessible component primitives without styling constraints
- **Framer Motion:** Powerful animation library for fireworks and micro-interactions
- **React Hook Form:** Performant forms with minimal re-renders

#### 3.1.3 Development Tools
```json
{
  "testing": "Jest + React Testing Library",
  "e2e": "Playwright",
  "linting": "ESLint + Prettier",
  "storybook": "Storybook 7.0+",
  "bundleAnalyzer": "Vite Bundle Analyzer"
}
```

### 3.2 Backend Stack

#### 3.2.1 Core Framework
```json
{
  "runtime": "Node.js 18+",
  "framework": "Express.js 4.18+",
  "language": "TypeScript 5.0+",
  "validation": "Zod",
  "orm": "Prisma 5.0+"
}
```

**Justification:**
- **Node.js 18:** Latest LTS with performance improvements and modern features
- **Express.js:** Mature, lightweight framework with extensive middleware ecosystem
- **Prisma:** Type-safe database access with excellent TypeScript integration
- **Zod:** Runtime type validation with TypeScript inference

#### 3.2.2 Database and Caching
```json
{
  "database": "PostgreSQL 15+",
  "cache": "Redis 7.0+",
  "migrations": "Prisma Migrate",
  "seeding": "Prisma Seed"
}
```

**Justification:**
- **PostgreSQL:** ACID compliance, JSON support, and excellent performance
- **Redis:** Fast in-memory caching for sessions and frequently accessed data
- **Prisma Migrate:** Version-controlled database schema changes

#### 3.2.3 Authentication and Security
```json
{
  "auth": "JWT with refresh tokens",
  "hashing": "bcrypt",
  "validation": "express-validator",
  "rateLimit": "express-rate-limit",
  "cors": "cors middleware"
}
```

### 3.3 Infrastructure Stack

#### 3.3.1 Deployment and Hosting
```json
{
  "frontend": "Vercel",
  "backend": "Railway",
  "database": "Railway PostgreSQL",
  "cdn": "Vercel Edge Network",
  "monitoring": "Vercel Analytics + Sentry"
}
```

**Justification:**
- **Vercel:** Optimized for React applications with automatic deployments
- **Railway:** Simple deployment for Node.js with integrated PostgreSQL
- **Edge Network:** Global CDN for fast content delivery

#### 3.3.2 CI/CD and Development
```json
{
  "versionControl": "Git + GitHub",
  "cicd": "GitHub Actions",
  "environments": "Development, Staging, Production",
  "secrets": "GitHub Secrets + Railway Environment Variables"
}
```

---

## 4. System Architecture

### 4.1 Application Architecture

#### 4.1.1 Frontend Architecture

```mermaid
graph TB
    subgraph "React Application"
        APP[App Component]
        ROUTER[React Router]
        
        subgraph "Context Providers"
            AUTH_CTX[Auth Context]
            TASK_CTX[Task Context]
            THEME_CTX[Theme Context]
        end
        
        subgraph "Feature Modules"
            TASKS[Task Management]
            AUTH_MOD[Authentication]
            PREFS[User Preferences]
        end
        
        subgraph "Shared Components"
            UI[UI Components]
            FORMS[Form Components]
            ANIMATIONS[Animation Components]
        end
        
        subgraph "Services"
            API[API Client]
            WS_CLIENT[WebSocket Client]
            STORAGE[Local Storage]
        end
    end
    
    APP --> ROUTER
    ROUTER --> AUTH_CTX
    AUTH_CTX --> TASK_CTX
    TASK_CTX --> THEME_CTX
    THEME_CTX --> TASKS
    TASKS --> UI
    TASKS --> FORMS
    TASKS --> ANIMATIONS
    TASKS --> API
    TASKS --> WS_CLIENT
    TASKS --> STORAGE
```

**Key Architectural Patterns:**
- **Component Composition:** Reusable components with clear interfaces
- **Context for State:** Global state management without prop drilling
- **Feature-Based Organization:** Code organized by business features
- **Service Layer:** Abstracted API and external service interactions

#### 4.1.2 Backend Architecture

```mermaid
graph TB
    subgraph "Express.js Application"
        APP[Express App]
        MIDDLEWARE[Middleware Stack]
        
        subgraph "Route Handlers"
            AUTH_ROUTES[Auth Routes]
            TASK_ROUTES[Task Routes]
            USER_ROUTES[User Routes]
        end
        
        subgraph "Business Logic"
            AUTH_SERVICE[Auth Service]
            TASK_SERVICE[Task Service]
            NOTIFICATION_SERVICE[Notification Service]
        end
        
        subgraph "Data Access"
            PRISMA[Prisma Client]
            REDIS_CLIENT[Redis Client]
        end
        
        subgraph "External Integrations"
            PUSH_SERVICE[Push Notifications]
            EMAIL_SERVICE[Email Service]
        end
    end
    
    APP --> MIDDLEWARE
    MIDDLEWARE --> AUTH_ROUTES
    MIDDLEWARE --> TASK_ROUTES
    MIDDLEWARE --> USER_ROUTES
    
    AUTH_ROUTES --> AUTH_SERVICE
    TASK_ROUTES --> TASK_SERVICE
    USER_ROUTES --> NOTIFICATION_SERVICE
    
    AUTH_SERVICE --> PRISMA
    TASK_SERVICE --> PRISMA
    NOTIFICATION_SERVICE --> REDIS_CLIENT
    
    AUTH_SERVICE --> EMAIL_SERVICE
    NOTIFICATION_SERVICE --> PUSH_SERVICE
```

**Key Architectural Patterns:**
- **Layered Architecture:** Clear separation between routes, services, and data access
- **Service Layer Pattern:** Business logic encapsulated in service classes
- **Repository Pattern:** Data access abstracted through Prisma
- **Middleware Pipeline:** Cross-cutting concerns handled by middleware

### 4.2 Data Architecture

#### 4.2.1 Database Schema Design

```sql
-- Users table
CREATE TABLE users (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email VARCHAR(255) UNIQUE NOT NULL,
    password_hash VARCHAR(255) NOT NULL,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    preferences JSONB DEFAULT '{}'::jsonb
);

-- Tasks table
CREATE TABLE tasks (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    description TEXT NOT NULL,
    due_date TIMESTAMP WITH TIME ZONE,
    status VARCHAR(20) NOT NULL DEFAULT 'pending',
    priority INTEGER NOT NULL DEFAULT 0,
    tags TEXT[] DEFAULT ARRAY[]::TEXT[],
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    completed_at TIMESTAMP WITH TIME ZONE
);

-- User sessions table
CREATE TABLE user_sessions (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    refresh_token VARCHAR(255) NOT NULL,
    expires_at TIMESTAMP WITH TIME ZONE NOT NULL,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- Notifications table
CREATE TABLE notifications (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    task_id UUID REFERENCES tasks(id) ON DELETE CASCADE,
    type VARCHAR(50) NOT NULL,
    scheduled_for TIMESTAMP WITH TIME ZONE NOT NULL,
    sent_at TIMESTAMP WITH TIME ZONE,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- Indexes for performance
CREATE INDEX idx_tasks_user_id_status ON tasks(user_id, status);
CREATE INDEX idx_tasks_due_date ON tasks(due_date) WHERE due_date IS NOT NULL;
CREATE INDEX idx_tasks_priority ON tasks(user_id, priority);
CREATE INDEX idx_notifications_scheduled ON notifications(scheduled_for) WHERE sent_at IS NULL;
CREATE INDEX idx_user_sessions_token ON user_sessions(refresh_token);
```

#### 4.2.2 Data Flow Patterns

```mermaid
sequenceDiagram
    participant Client
    participant API
    participant Cache
    participant DB
    participant WebSocket
    
    Note over Client,WebSocket: Task Creation Flow
    Client->>API: POST /api/tasks
    API->>DB: INSERT task
    DB-->>API: Task created
    API->>Cache: Cache task data
    API-->>Client: 201 Created
    API->>WebSocket: Broadcast task created
    WebSocket-->>Client: Real-time update
    
    Note over Client,WebSocket: Task Completion Flow
    Client->>API: PUT /api/tasks/:id/complete
    API->>DB: UPDATE task status
    DB-->>API: Task updated
    API->>Cache: Update cached data
    API-->>Client: 200 OK
    API->>WebSocket: Broadcast completion
    WebSocket-->>Client: Trigger fireworks
```

### 4.3 API Architecture

#### 4.3.1 RESTful API Design

```typescript
// API Endpoint Structure
interface APIEndpoints {
  // Authentication
  'POST /api/auth/register': {
    body: { email: string; password: string };
    response: { user: User; tokens: AuthTokens };
  };
  
  'POST /api/auth/login': {
    body: { email: string; password: string };
    response: { user: User; tokens: AuthTokens };
  };
  
  'POST /api/auth/refresh': {
    body: { refreshToken: string };
    response: { accessToken: string };
  };
  
  // Tasks
  'GET /api/tasks': {
    query?: { status?: TaskStatus; limit?: number; offset?: number };
    response: { tasks: Task[]; total: number };
  };
  
  'POST /api/tasks': {
    body: { description: string; dueDate?: Date; tags?: string[] };
    response: { task: Task };
  };
  
  'PUT /api/tasks/:id': {
    params: { id: string };
    body: Partial<Task>;
    response: { task: Task };
  };
  
  'DELETE /api/tasks/:id': {
    params: { id: string };
    response: { success: boolean };
  };
  
  'PUT /api/tasks/reorder': {
    body: { taskIds: string[] };
    response: { tasks: Task[] };
  };
  
  // User preferences
  'GET /api/user/preferences': {
    response: { preferences: UserPreferences };
  };
  
  'PUT /api/user/preferences': {
    body: Partial<UserPreferences>;
    response: { preferences: UserPreferences };
  };
}
```

#### 4.3.2 WebSocket Events

```typescript
// WebSocket Event Types
interface WebSocketEvents {
  // Client to Server
  'task:subscribe': { userId: string };
  'task:unsubscribe': { userId: string };
  
  // Server to Client
  'task:created': { task: Task };
  'task:updated': { task: Task };
  'task:deleted': { taskId: string };
  'task:reordered': { tasks: Task[] };
  'notification:scheduled': { notification: Notification };
}
```

---

## 5. Security Architecture

### 5.1 Authentication and Authorization

#### 5.1.1 JWT Authentication Flow

```mermaid
sequenceDiagram
    participant Client
    participant API
    participant AuthService
    participant DB
    
    Client->>API: POST /auth/login
    API->>AuthService: Validate credentials
    AuthService->>DB: Query user
    DB-->>AuthService: User data
    AuthService->>AuthService: Verify password
    AuthService->>AuthService: Generate JWT tokens
    AuthService-->>API: Access + Refresh tokens
    API-->>Client: Tokens + User data
    
    Note over Client,DB: Subsequent requests
    Client->>API: Request with Access Token
    API->>AuthService: Verify token
    AuthService-->>API: User context
    API-->>Client: Protected resource
```

#### 5.1.2 Security Measures

```typescript
// Security Configuration
const securityConfig = {
  // JWT Configuration
  jwt: {
    accessTokenExpiry: '15m',
    refreshTokenExpiry: '7d',
    algorithm: 'HS256',
    issuer: 'simple-todo-app',
  },
  
  // Password Requirements
  password: {
    minLength: 8,
    requireUppercase: true,
    requireLowercase: true,
    requireNumbers: true,
    requireSpecialChars: false,
  },
  
  // Rate Limiting
  rateLimits: {
    auth: { windowMs: 15 * 60 * 1000, max: 5 }, // 5 attempts per 15 minutes
    api: { windowMs: 15 * 60 * 1000, max: 100 }, // 100 requests per 15 minutes
    tasks: { windowMs: 60 * 1000, max: 30 }, // 30 task operations per minute
  },
  
  // CORS Configuration
  cors: {
    origin: process.env.ALLOWED_ORIGINS?.split(',') || ['http://localhost:3000'],
    credentials: true,
    methods: ['GET', 'POST', 'PUT', 'DELETE'],
  },
};
```

### 5.2 Data Protection

#### 5.2.1 Input Validation and Sanitization

```typescript
// Input Validation Schemas
const taskValidation = {
  create: z.object({
    description: z.string()
      .min(1, 'Description is required')
      .max(280, 'Description too long')
      .refine(val => !/<script/i.test(val), 'Invalid content'),
    dueDate: z.date().optional(),
    tags: z.array(z.string()).max(3).optional(),
  }),
  
  update: z.object({
    description: z.string().min(1).max(280).optional(),
    dueDate: z.date().nullable().optional(),
    status: z.enum(['pending', 'completed', 'overdue']).optional(),
    priority: z.number().int().min(0).optional(),
  }),
};

// Sanitization Middleware
const sanitizeInput = (req: Request, res: Response, next: NextFunction) => {
  const sanitize = (obj: any): any => {
    if (typeof obj === 'string') {
      return DOMPurify.sanitize(obj, { ALLOWED_TAGS: [] });
    }
    if (Array.isArray(obj)) {
      return obj.map(sanitize);
    }
    if (obj && typeof obj === 'object') {
      return Object.fromEntries(
        Object.entries(obj).map(([key, value]) => [key, sanitize(value)])
      );
    }
    return obj;
  };
  
  req.body = sanitize(req.body);
  next();
};
```

### 5.3 Infrastructure Security

#### 5.3.1 Environment Configuration

```typescript
// Environment Variables
interface EnvironmentConfig {
  // Database
  DATABASE_URL: string;
  REDIS_URL: string;
  
  // Authentication
  JWT_SECRET: string;
  JWT_REFRESH_SECRET: string;
  
  // External Services
  PUSH_NOTIFICATION_KEY: string;
  SENTRY_DSN: string;
  
  // Security
  ALLOWED_ORIGINS: string;
  RATE_LIMIT_REDIS_URL: string;
  
  // Feature Flags
  ENABLE_WEBSOCKETS: boolean;
  ENABLE_PUSH_NOTIFICATIONS: boolean;
}
```

---

## 6. Performance Architecture

### 6.1 Frontend Performance

#### 6.1.1 Code Splitting Strategy

```typescript
// Route-based code splitting
const TaskDashboard = lazy(() => import('./pages/TaskDashboard'));
const Settings = lazy(() => import('./pages/Settings'));
const Auth = lazy(() => import('./pages/Auth'));

// Component-based splitting for heavy components
const FireworksAnimation = lazy(() => import('./components/FireworksAnimation'));
const DragDropList = lazy(() => import('./components/DragDropList'));

// Preloading strategy
const preloadComponents = () => {
  // Preload likely next components
  import('./components/FireworksAnimation');
  import('./pages/Settings');
};
```

#### 6.1.2 Caching Strategy

```typescript
// Service Worker Caching
const cacheStrategy = {
  // Static assets - Cache First
  staticAssets: {
    strategy: 'CacheFirst',
    cacheName: 'static-assets-v1',
    patterns: [/\.(?:js|css|woff2?|png|jpg|svg)$/],
  },
  
  // API responses - Network First with fallback
  apiResponses: {
    strategy: 'NetworkFirst',
    cacheName: 'api-cache-v1',
    patterns: [/\/api\/tasks/],
    networkTimeoutSeconds: 3,
  },
  
  // HTML - Network First
  pages: {
    strategy: 'NetworkFirst',
    cacheName: 'pages-v1',
    patterns: [/\.html$/],
  },
};
```

### 6.2 Backend Performance

#### 6.2.1 Database Optimization

```sql
-- Performance-optimized queries
-- Task list query with pagination
SELECT t.*, 
       CASE 
         WHEN t.due_date < NOW() AND t.status = 'pending' THEN 'overdue'
         ELSE t.status 
       END as computed_status
FROM tasks t 
WHERE t.user_id = $1 
  AND t.status != 'completed'
ORDER BY 
  CASE WHEN t.due_date < NOW() AND t.status = 'pending' THEN 0 ELSE 1 END,
  t.priority ASC,
  t.created_at DESC
LIMIT $2 OFFSET $3;

-- Batch task reordering
UPDATE tasks 
SET priority = new_priorities.priority,
    updated_at = NOW()
FROM (VALUES 
  ($1::uuid, $2::integer),
  ($3::uuid, $4::integer)
  -- ... more values
) AS new_priorities(id, priority)
WHERE tasks.id = new_priorities.id
  AND tasks.user_id = $5;
```

#### 6.2.2 Caching Strategy

```typescript
// Redis caching patterns
class CacheService {
  // User task list caching
  async getUserTasks(userId: string): Promise<Task[]> {
    const cacheKey = `user:${userId}:tasks`;
    const cached = await redis.get(cacheKey);
    
    if (cached) {
      return JSON.parse(cached);
    }
    
    const tasks = await prisma.task.findMany({
      where: { userId },
      orderBy: [{ priority: 'asc' }, { createdAt: 'desc' }],
    });
    
    await redis.setex(cacheKey, 300, JSON.stringify(tasks)); // 5 min cache
    return tasks;
  }
  
  // Invalidate cache on task changes
  async invalidateUserCache(userId: string): Promise<void> {
    await redis.del(`user:${userId}:tasks`);
  }
}
```

### 6.3 Monitoring and Observability

#### 6.3.1 Performance Monitoring

```typescript
// Performance tracking
class PerformanceMonitor {
  // Track API response times
  trackAPIPerformance(req: Request, res: Response, next: NextFunction) {
    const start = Date.now();
    
    res.on('finish', () => {
      const duration = Date.now() - start;
      
      // Log slow requests
      if (duration > 1000) {
        logger.warn('Slow API request', {
          method: req.method,
          url: req.url,
          duration,
          userId: req.user?.id,
        });
      }
      
      // Send metrics to monitoring service
      metrics.histogram('api_request_duration', duration, {
        method: req.method,
        route: req.route?.path,
        status: res.statusCode.toString(),
      });
    });
    
    next();
  }
  
  // Track database query performance
  trackDatabasePerformance() {
    return Prisma.middleware(async (params, next) => {
      const start = Date.now();
      const result = await next(params);
      const duration = Date.now() - start;
      
      metrics.histogram('db_query_duration', duration, {
        model: params.model,
        action: params.action,
      });
      
      return result;
    });
  }
}
```

---

## 7. Deployment Architecture

### 7.1 Infrastructure Overview

```mermaid
graph TB
    subgraph "Production Environment"
        subgraph "Vercel (Frontend)"
            EDGE[Edge Functions]
            CDN[Global CDN]
            STATIC[Static Assets]
        end
        
        subgraph "Railway (Backend)"
            API_PROD[API Server]
            DB_PROD[(PostgreSQL)]
            REDIS_PROD[(Redis)]
        end
        
        subgraph "External Services"
            SENTRY[Error Monitoring]
            ANALYTICS[Analytics]
            PUSH_PROD[Push Notifications]
        end
    end
    
    subgraph "Staging Environment"
        VERCEL_STAGING[Vercel Preview]
        RAILWAY_STAGING[Railway Staging]
        DB_STAGING[(Test Database)]
    end
    
    subgraph "Development Environment"
        LOCAL_DEV[Local Development]
        DOCKER[Docker Compose]
        LOCAL_DB[(Local PostgreSQL)]
    end
    
    CDN --> API_PROD
    API_PROD --> DB_PROD
    API_PROD --> REDIS_PROD
    API_PROD --> SENTRY
    API_PROD --> ANALYTICS
    API_PROD --> PUSH_PROD
```

### 7.2 CI/CD Pipeline

#### 7.2.1 GitHub Actions Workflow

```yaml
# .github/workflows/ci-cd.yml
name: CI/CD Pipeline

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]

jobs:
  test-frontend:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-node@v3
        with:
          node-version: '18'
          cache: 'npm'
          cache-dependency-path: frontend/package-lock.json
      
      - name: Install dependencies
        run: cd frontend && npm ci
      
      - name: Run linting
        run: cd frontend && npm run lint
      
      - name: Run type checking
        run: cd frontend && npm run type-check
      
      - name: Run unit tests
        run: cd frontend && npm run test:coverage
      
      - name: Run E2E tests
        run: cd frontend && npm run test:e2e
      
      - name: Build application
        run: cd frontend && npm run build

  test-backend:
    runs-on: ubuntu-latest
    services:
      postgres:
        image: postgres:15
        env:
          POSTGRES_PASSWORD: test
        options: >-
          --health-cmd pg_isready
          --health-interval 10s
          --health-timeout 5s
          --health-retries 5
    
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-node@v3
        with:
          node-version: '18'
          cache: 'npm'
          cache-dependency-path: backend/package-lock.json
      
      - name: Install dependencies
        run: cd backend && npm ci
      
      - name: Run linting
        run: cd backend && npm run lint
      
      - name: Run type checking
        run: cd backend && npm run type-check
      
      - name: Run database migrations
        run: cd backend && npm run db:migrate
        env:
          DATABASE_URL: postgresql://postgres:test@localhost:5432/test
      
      - name: Run tests
        run: cd backend && npm run test:coverage
        env:
          DATABASE_URL: postgresql://postgres:test@localhost:5432/test

  deploy-staging:
    needs: [test-frontend, test-backend]
    if: github.ref == 'refs/heads/develop'
    runs-on: ubuntu-latest
    steps:
      - name: Deploy Frontend to Vercel Preview
        uses: vercel/action@v1
        with:
          vercel-token: ${{ secrets.VERCEL_TOKEN }}
          vercel-args: '--prebuilt'
          working-directory: frontend
      
      - name: Deploy Backend to Railway Staging
        uses: railway-deploy@v1
        with:
          railway-token: ${{ secrets.RAILWAY_TOKEN }}
          service: backend-staging

  deploy-production:
    needs: [test-frontend, test-backend]
    if: github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    steps:
      - name: Deploy Frontend to Vercel Production
        uses: vercel/action@v1
        with:
          vercel-token: ${{ secrets.VERCEL_TOKEN }}
          vercel-args: '--prod'
          working-directory: frontend
      
      - name: Deploy Backend to Railway Production
        uses: railway-deploy@v1
        with:
          railway-token: ${{ secrets.RAILWAY_TOKEN }}
          service: backend-production
      
      - name: Run database migrations
        run: |
          curl -X POST "${{ secrets.RAILWAY_API_URL }}/migrate" \
            -H "Authorization: Bearer ${{ secrets.RAILWAY_API_KEY }}"
```

### 7.3 Environment Configuration

#### 7.3.1 Environment Variables

```bash
# Development (.env.local)
NODE_ENV=development
DATABASE_URL=postgresql://localhost:5432/todoapp_dev
REDIS_URL=redis://localhost:6379
JWT_SECRET=dev-secret-key
FRONTEND_URL=http://localhost:3000
ENABLE_DEBUG_LOGS=true

# Staging (.env.staging)
NODE_ENV=staging
DATABASE_URL=${RAILWAY_DATABASE_URL}
REDIS_URL=${RAILWAY_REDIS_URL}
JWT_SECRET=${JWT_SECRET}
FRONTEND_URL=https://todoapp-staging.vercel.app
SENTRY_DSN=${SENTRY_DSN}

# Production (.env.production)
NODE_ENV=production
DATABASE_URL=${RAILWAY_DATABASE_URL}
REDIS_URL=${RAILWAY_REDIS_URL}
JWT_SECRET=${JWT_SECRET}
JWT_REFRESH_SECRET=${JWT_REFRESH_SECRET}
FRONTEND_URL=https://todoapp.vercel.app
SENTRY_DSN=${SENTRY_DSN}
PUSH_NOTIFICATION_KEY=${PUSH_NOTIFICATION_KEY}
```

---

## 8. Scalability Considerations

### 8.1 Horizontal Scaling Strategy

#### 8.1.1 Database Scaling

```sql
-- Read replica configuration
-- Primary database handles writes
-- Read replicas handle read queries

-- Connection pooling configuration
-- Max connections: 100
-- Pool size per instance: 10
-- Connection timeout: 30s

-- Query optimization for scale
CREATE INDEX CONCURRENTLY idx_tasks_user_status_priority 
ON tasks(user_id, status, priority) 
WHERE status IN ('pending', 'overdue');

-- Partitioning strategy for large datasets
CREATE TABLE tasks_2024 PARTITION OF tasks
FOR VALUES FROM ('2024-01-01') TO ('2025-01-01');
```

#### 8.1.2 Caching Strategy at Scale

```typescript
// Multi-level caching
class ScalableCacheService {
  // L1: Application-level cache (in-memory)
  private memoryCache = new Map<string, { data: any; expires: number }>();
  
  // L2: Redis cache (shared across instances)
  private redisCache: Redis;
  
  // L3: CDN cache (for static content)
  
  async get<T>(key: string): Promise<T | null> {
    // Check L1 cache first
    const memCached = this.memoryCache.get(key);
    if (memCached && memCached.expires > Date.now()) {
      return memCached.data;
    }
    
    // Check L2 cache
    const redisCached = await this.redisCache.get(key);
    if (redisCached) {
      const data = JSON.parse(redisCached);
      // Populate L1 cache
      this.memoryCache.set(key, {
        data,
        expires: Date.now() + 60000, // 1 minute L1 cache
      });
      return data;
    }
    
    return null;
  }
}
```

### 8.2 Performance Monitoring at Scale

```typescript
// Metrics collection for scaling decisions
class ScalabilityMetrics {
  // Database connection pool monitoring
  monitorConnectionPool() {
    setInterval(() => {
      const poolStats = prisma.$metrics.histogram('db_pool_connections');
      
      if (poolStats.mean > 80) { // 80% of pool used
        logger.warn('Database connection pool near capacity', poolStats);
        // Trigger scaling alert
      }
    }, 30000);
  }
  
  // API response time monitoring
  monitorAPIPerformance() {
    const responseTimeThresholds = {
      p50: 200,  // 50th percentile < 200ms
      p95: 500,  // 95th percentile < 500ms
      p99: 1000, // 99th percentile < 1s
    };
    
    // Alert if thresholds exceeded
    metrics.on('api_response_time', (data) => {
      if (data.p95 > responseTimeThresholds.p95) {
        // Trigger auto-scaling or alert
        this.triggerScalingEvent('api_performance_degradation', data);
      }
    });
  }
}
```

---

## 9. Development Guidelines

### 9.1 Code Organization

#### 9.1.1 Frontend Structure

```
frontend/
├── src/
│   ├── components/          # Reusable UI components
│   │   ├── ui/             # Basic UI primitives
│   │   ├── forms/          # Form components
│   │   └── animations/     # Animation components
│   ├── features/           # Feature-based modules
│   │   ├── tasks/          # Task management
│   │   │   ├── components/ # Task-specific components
│   │   │   ├── hooks/      # Task-related hooks
│   │   │   ├── services/   # Task API services
│   │   │   └── types/      # Task type definitions
│   │   ├── auth/           # Authentication
│   │   └── preferences/    # User preferences
│   ├── hooks/              # Shared custom hooks
│   ├── services/           # API and external services
│   ├── utils/              # Utility functions
│   ├── types/              # Global type definitions
│   └── constants/          # App constants
├── public/                 # Static assets
└── tests/                  # Test files
```

#### 9.1.2 Backend Structure

```
backend/
├── src/
│   ├── controllers/        # Route handlers
│   ├── services/           # Business logic
│   ├── middleware/         # Express middleware
│   ├── models/             # Data models (Prisma)
│   ├── utils/              # Utility functions
│   ├── types/              # Type definitions
│   └── config/             # Configuration
├── prisma/                 # Database schema and migrations
├── tests/                  # Test files
└── scripts/                # Utility scripts
```

### 9.2 Development Standards

#### 9.2.1 Code Quality Standards

```typescript
// TypeScript configuration for strict type checking
{
  "compilerOptions": {
    "strict": true,
    "noUnusedLocals": true,
    "noUnusedParameters": true,
    "noImplicitReturns": true,
    "noFallthroughCasesInSwitch": true,
    "exactOptionalPropertyTypes": true
  }
}

// ESLint configuration for code quality
{
  "extends": [
    "@typescript-eslint/recommended",
    "@typescript-eslint/recommended-requiring-type-checking"
  ],
  "rules": {
    "@typescript-eslint/no-unused-vars": "error",
    "@typescript-eslint/explicit-function-return-type": "warn",
    "prefer-const": "error",
    "no-var": "error"
  }
}
```

#### 9.2.2 Testing Standards

```typescript
// Test coverage requirements
const testingStandards = {
  unitTests: {
    coverage: {
      statements: 80,
      branches: 75,
      functions: 80,
      lines: 80,
    },
    required: [
      'All service functions',
      'All utility functions',
      'Critical business logic',
      'Error handling paths',
    ],
  },
  
  integrationTests: {
    required: [
      'API endpoint functionality',
      'Database operations',
      'Authentication flows',
      'WebSocket connections',
    ],
  },
  
  e2eTests: {
    required: [
      'Complete user journeys',
      'Critical business flows',
      'Cross-browser compatibility',
      'Mobile responsiveness',
    ],
  },
};
```

---

## 10. Development Workflow and Story Management

### 10.1 Pre-Development Story Setup

#### 10.1.1 Branch Management Protocol

Before starting development on any new story, developers must follow this standardized workflow:

```bash
# 1. Ensure main branch is up to date
git checkout main
git pull origin main

# 2. Create new feature branch with standardized naming
git checkout -b feature/E001-S001-basic-task-creation
# Format: feature/{EPIC-ID}-{STORY-ID}-{story-description-kebab-case}

# 3. Verify branch creation and push to remote
git push -u origin feature/E001-S001-basic-task-creation
```

#### 10.1.2 Story Branch Naming Convention

The branch naming follows a strict pattern to ensure traceability:

- **Format:** `feature/{EPIC-ID}-{STORY-ID}-{description}`
- **Examples:**
  - `feature/E001-S001-basic-task-creation`
  - `feature/E002-S002-visual-status-indicators`
  - `feature/E003-S001-drag-drop-reordering`
  - `feature/E004-S001-fireworks-animation-system`
  - `feature/E005-S001-automatic-overdue-detection`

#### 10.1.3 Pre-Development Checklist

Before starting development, ensure:

- [ ] Main branch is up to date with latest changes
- [ ] New feature branch created with correct naming convention
- [ ] Story requirements and acceptance criteria reviewed
- [ ] Dependencies and technical requirements understood
- [ ] Development environment properly configured
- [ ] Related stories or dependencies identified

### 10.2 Post-Development Story Completion

#### 10.2.1 Pull Request Creation Protocol

Upon completion of story development, create a Pull Request following these guidelines:

```bash
# 1. Ensure all changes are committed and pushed
git add .
git commit -m "feat: implement basic task creation functionality

- Add task creation form with validation
- Implement task storage in database
- Add visual confirmation feedback
- Include unit tests for core functionality

Closes #E001-S001"

git push origin feature/E001-S001-basic-task-creation

# 2. Create Pull Request via GitHub CLI (recommended)
gh pr create --title "feat: Basic Task Creation (E001-S001)" \
  --body "## Description
Implements basic task creation functionality as specified in story E001-S001.

## Changes
- Added task creation form with real-time validation
- Implemented database storage with Prisma
- Added visual confirmation with success animation
- Included comprehensive unit tests

## Testing
- [x] Unit tests pass
- [x] Integration tests pass
- [x] Manual testing completed
- [x] Cross-browser testing completed

## Screenshots
[Include relevant screenshots]

## Related
- Epic: E001 - Rapid Task Creation
- Story: E001-S001 - Basic Task Creation
- Closes #E001-S001" \
  --reviewer @copilot \
  --assignee @self
```

#### 10.2.2 Pull Request Best Practices

##### 10.2.2.1 PR Size Guidelines

**Target Size:** Maximum 400 lines of changes (additions + deletions)

```typescript
// Example of well-sized PR
// ✅ Good: Focused, single responsibility
interface TaskCreationPR {
  changes: {
    additions: 150,
    deletions: 50,
    total: 200 // Well within 400 line limit
  },
  scope: "Single story implementation",
  reviewTime: "< 2 hours"
}

// ❌ Avoid: Large, multi-story PR
interface LargePR {
  changes: {
    additions: 800,
    deletions: 200,
    total: 1000 // Exceeds recommended limit
  },
  scope: "Multiple stories and refactoring",
  reviewTime: "> 1 day"
}
```

##### 10.2.2.2 PR Description Template

```markdown
## 📋 Story Information
- **Epic:** E001 - Rapid Task Creation
- **Story:** E001-S001 - Basic Task Creation
- **Story Points:** 3
- **Assignee:** [Developer Name]

## 🎯 What Changed
Brief description of the changes made to implement the story.

## 🔧 Technical Details
- **Files Modified:** List of key files changed
- **Dependencies:** Any new dependencies added
- **Database Changes:** Schema modifications if any
- **API Changes:** New endpoints or modifications

## ✅ Acceptance Criteria Met
- [ ] Criterion 1: User can create a task by typing description
- [ ] Criterion 2: Form validates input before submission
- [ ] Criterion 3: Success feedback is provided after creation
- [ ] Criterion 4: Task appears in list immediately

## 🧪 Testing
- [ ] Unit tests written and passing
- [ ] Integration tests written and passing
- [ ] Manual testing completed
- [ ] Cross-browser testing (Chrome, Firefox, Safari)
- [ ] Mobile responsiveness verified

## 📸 Screenshots/Demo
[Include screenshots or GIF demonstrating the functionality]

## 🔗 Related
- Closes #[story-number]
- Related to #[related-issue]
- Depends on #[dependency-issue]

## 📝 Notes
Any additional context, assumptions, or decisions made during development.
```

##### 10.2.2.3 Review Process

**Required Reviewers:**
- **@copilot** (always required)
- **Tech Lead** (for architectural changes)
- **Product Owner** (for UI/UX changes)

**Review Timeline:**
- **Target Review Time:** < 24 hours
- **Maximum Review Time:** 48 hours
- **Escalation:** If no review within 24h, ping reviewers

**Review Checklist:**
```markdown
## Code Review Checklist

### Functionality
- [ ] Code implements story requirements correctly
- [ ] All acceptance criteria are met
- [ ] Edge cases are handled appropriately
- [ ] Error handling is comprehensive

### Code Quality
- [ ] Code follows project conventions
- [ ] Functions are focused and single-purpose
- [ ] Variable and function names are descriptive
- [ ] Comments explain complex logic

### Testing
- [ ] Unit tests cover new functionality
- [ ] Integration tests verify API behavior
- [ ] Test coverage meets project standards
- [ ] Tests are maintainable and clear

### Security
- [ ] Input validation is implemented
- [ ] No sensitive data exposed
- [ ] Authentication/authorization checks in place
- [ ] SQL injection prevention verified

### Performance
- [ ] No obvious performance bottlenecks
- [ ] Database queries are optimized
- [ ] Frontend components are efficient
- [ ] Caching strategy is appropriate
```

#### 10.2.3 PR Metrics and Monitoring

##### 10.2.3.1 Key Metrics to Track

```typescript
interface PRMetrics {
  // Size metrics
  size: {
    linesChanged: number; // Target: < 400
    filesChanged: number; // Target: < 20
    complexity: 'low' | 'medium' | 'high';
  };
  
  // Time metrics
  timing: {
    developmentTime: number; // Hours spent
    reviewTime: number; // Hours to first review
    totalTime: number; // Hours to merge
  };
  
  // Quality metrics
  quality: {
    testCoverage: number; // Percentage
    lintingErrors: number; // Should be 0
    securityIssues: number; // Should be 0
    bugsFound: number; // Post-merge bugs
  };
  
  // Collaboration metrics
  collaboration: {
    reviewComments: number; // Should be > 0
    iterations: number; // Number of review cycles
    approvers: string[]; // List of approvers
  };
}
```

##### 10.2.3.2 Automated Quality Gates

```yaml
# GitHub Actions workflow for PR validation
name: PR Quality Gates

on:
  pull_request:
    types: [opened, synchronize]

jobs:
  quality-check:
    runs-on: ubuntu-latest
    steps:
      - name: Check PR Size
        run: |
          CHANGES=$(git diff --numstat HEAD~1 | awk '{sum+=$1+$2} END {print sum}')
          if [ $CHANGES -gt 400 ]; then
            echo "❌ PR too large: $CHANGES lines (max: 400)"
            exit 1
          else
            echo "✅ PR size acceptable: $CHANGES lines"
          fi
      
      - name: Run Tests
        run: |
          npm test -- --coverage
          npm run test:e2e
      
      - name: Security Scan
        run: |
          npm audit
          npm run security:scan
      
      - name: Code Quality
        run: |
          npm run lint
          npm run type-check
          npm run format:check
```

#### 10.2.4 Post-Merge Activities

##### 10.2.4.1 Immediate Post-Merge

```bash
# 1. Clean up feature branch
git checkout main
git pull origin main
git branch -d feature/E001-S001-basic-task-creation
git push origin --delete feature/E001-S001-basic-task-creation

# 2. Update story status in project management tool
# Mark story as completed and move to "Done" column

# 3. Deploy to staging (if not automated)
# Verify functionality in staging environment
```

##### 10.2.4.2 Monitoring and Validation

```typescript
// Post-merge monitoring checklist
interface PostMergeValidation {
  // Immediate validation (within 1 hour)
  immediate: {
    stagingDeployment: boolean;
    smokeTestsPass: boolean;
    noErrorsInLogs: boolean;
    performanceBaseline: boolean;
  };
  
  // Short-term monitoring (within 24 hours)
  shortTerm: {
    userFeedback: 'positive' | 'neutral' | 'negative';
    errorRate: number; // Should be < 1%
    performanceImpact: 'improved' | 'neutral' | 'degraded';
    featureAdoption: number; // Usage metrics
  };
  
  // Long-term monitoring (within 1 week)
  longTerm: {
    bugReports: number; // Should be 0
    performanceRegression: boolean;
    userSatisfaction: number; // 1-5 scale
    businessImpact: 'positive' | 'neutral' | 'negative';
  };
}
```

### 10.3 Story Development Lifecycle

#### 10.3.1 Complete Development Flow

```mermaid
graph TD
    A[Story Assigned] --> B[Pre-Development Setup]
    B --> C[Create Feature Branch]
    C --> D[Development Work]
    D --> E[Local Testing]
    E --> F[Commit & Push]
    F --> G[Create Pull Request]
    G --> H[Code Review]
    H --> I{Review Approved?}
    I -->|No| J[Address Feedback]
    J --> H
    I -->|Yes| K[Merge to Main]
    K --> L[Deploy to Staging]
    L --> M[Post-Merge Validation]
    M --> N[Clean Up Branch]
    N --> O[Story Complete]
    
    style A fill:#e1f5fe
    style O fill:#c8e6c9
    style I fill:#fff3e0
```

#### 10.3.2 Quality Assurance Integration

```typescript
// Quality gates throughout development process
interface QualityGates {
  development: {
    // During development
    localTesting: boolean;
    unitTests: boolean;
    linting: boolean;
    typeChecking: boolean;
  };
  
  preCommit: {
    // Before committing
    preCommitHooks: boolean;
    stagedFilesValidation: boolean;
    commitMessageFormat: boolean;
  };
  
  prePush: {
    // Before pushing
    fullTestSuite: boolean;
    buildVerification: boolean;
    securityScan: boolean;
  };
  
  preMerge: {
    // Before merging
    ciPipeline: boolean;
    codeReview: boolean;
    securityReview: boolean;
    performanceCheck: boolean;
  };
}
```

---

## 11. Migration and Rollback Strategy

### 11.1 Database Migration Strategy

```typescript
// Database migration best practices
class MigrationStrategy {
  // Backward-compatible migrations
  async addColumn() {
    // ✅ Safe: Add nullable column
    await prisma.$executeRaw`
      ALTER TABLE tasks 
      ADD COLUMN new_field TEXT DEFAULT NULL;
    `;
  }
  
  async removeColumn() {
    // ⚠️ Requires careful planning
    // Step 1: Deploy code that doesn't use the column
    // Step 2: Remove column in separate migration
    await prisma.$executeRaw`
      ALTER TABLE tasks 
      DROP COLUMN old_field;
    `;
  }
  
  // Zero-downtime deployment strategy
  async deployWithMigration() {
    // 1. Run backward-compatible migrations
    // 2. Deploy new application version
    // 3. Run cleanup migrations if needed
  }
}
```

### 11.2 Rollback Procedures

```bash
#!/bin/bash
# Rollback script for production deployments

# Frontend rollback (Vercel)
vercel rollback --token=$VERCEL_TOKEN --scope=$VERCEL_SCOPE

# Backend rollback (Railway)
railway rollback --service=backend-production --to-deployment=$PREVIOUS_DEPLOYMENT_ID

# Database rollback (if needed)
# Note: Database rollbacks are more complex and should be avoided
# Use feature flags to disable functionality instead
```

---

## 12. Conclusion and Next Steps

### 12.1 Architecture Summary

This architecture provides a solid foundation for the Simple Todo-List App that:

- **Scales efficiently** from MVP to 10,000+ users
- **Maintains simplicity** while supporting complex features like real-time updates and animations
- **Ensures performance** with sub-second response times and 60fps animations
- **Provides security** with industry-standard authentication and data protection
- **Enables rapid development** with modern tooling and clear separation of concerns

### 12.2 Implementation Phases

#### Phase 1: Foundation (Weeks 1-4)
- Set up development environment and CI/CD pipeline
- Implement basic authentication and user management
- Create core task CRUD operations
- Deploy to staging environment

#### Phase 2: Core Features (Weeks 5-8)
- Implement task prioritization and drag-and-drop
- Add fireworks animation system
- Build notification system
- Optimize for mobile devices

#### Phase 3: Polish and Scale (Weeks 9-12)
- Performance optimization and caching
- Comprehensive testing and monitoring
- Production deployment and monitoring setup
- Documentation and team handoff

### 12.3 Success Criteria

- **Performance:** All Core Web Vitals targets met (LCP < 2.5s, FID < 100ms, CLS < 0.1)
- **Scalability:** System handles 1,000 concurrent users with < 500ms response times
- **Reliability:** 99.5% uptime with automated monitoring and alerting
- **Security:** Zero critical vulnerabilities and GDPR compliance
- **Developer Experience:** New developers can contribute within 1 day of onboarding

---

**Document Status:** Complete v1.0  
**Next Review Date:** October 10, 2025  
**Approval Required From:** Engineering Lead, DevOps Lead, Security Lead, Product Manager

---

*This architecture document serves as the definitive technical blueprint for the Simple Todo-List App. All development decisions should align with the principles and patterns defined in this document.*


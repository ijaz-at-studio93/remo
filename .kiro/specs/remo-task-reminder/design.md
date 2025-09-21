# Design Document

## Overview

REMO is a React Native mobile application built with Expo that provides task management with flexible reminder capabilities. The app uses SQLite for local data persistence and Expo's notification system for reminders. The architecture follows a modular approach with clear separation between data, business logic, and presentation layers.

## Architecture

### Technology Stack
- **Framework**: Expo (React Native)
- **Database**: SQLite (expo-sqlite)
- **Notifications**: Expo Notifications
- **Navigation**: Expo Router (file-based routing)
- **State Management**: Zustand
- **Form Management**: TanStack Form with Zod validation
- **Styling**: React Native StyleSheet with custom theme system

### Application Structure
```
app/                    # Expo Router file-based routing
├── (tabs)/            # Tab-based navigation
│   ├── index.tsx      # Task list screen
│   ├── completed.tsx  # Completed tasks screen
│   └── _layout.tsx    # Tab layout
├── task/
│   ├── [id].tsx       # Edit task screen
│   └── new.tsx        # Create task screen
└── _layout.tsx        # Root layout

src/
├── components/        # Reusable UI components
├── services/          # Business logic and external services
├── database/          # Database schema and operations
├── types/             # TypeScript type definitions
├── utils/             # Utility functions
├── stores/            # Zustand stores
├── schemas/           # Zod validation schemas
└── constants/         # App constants and configuration
```

## Components and Interfaces

### Core Data Models

#### Task Interface
```typescript
interface Task {
  id: string;
  title: string;
  description?: string;
  priority: 'high' | 'medium' | 'low';
  completed: boolean;
  createdAt: Date;
  completedAt?: Date;
  reminders: Reminder[];
}
```

#### Reminder Interface
```typescript
interface Reminder {
  id: string;
  taskId: string;
  type: 'minutes' | 'hourly' | 'weekly' | 'monthly';
  interval: number;
  specificDays?: number[]; // For weekly (0-6, Sunday-Saturday)
  specificDates?: number[]; // For monthly (1-31)
  nextTrigger: Date;
  notificationId?: string;
}
```

### Screen Components

#### TaskListScreen
- Displays all active tasks
- Provides task completion toggle
- Handles task deletion with confirmation
- Navigates to task creation/editing
- Shows empty state when no tasks exist

#### TaskFormScreen
- Handles task creation and editing using TanStack Form
- Manages form validation with Zod schemas
- Configures reminder settings with type-safe validation
- Provides priority selection with real-time validation feedback

#### CompletedTasksScreen
- Shows completed tasks with timestamps
- Allows permanent deletion of completed tasks

### Service Layer

#### DatabaseService
- Manages SQLite database initialization
- Provides CRUD operations for tasks and reminders
- Handles database migrations

#### NotificationService
- Manages notification permissions
- Schedules and cancels local notifications
- Handles notification interactions

#### TaskService
- Orchestrates task operations
- Manages reminder scheduling
- Handles business logic validation

## Data Models

### Database Schema

#### Tasks Table
```sql
CREATE TABLE tasks (
  id TEXT PRIMARY KEY,
  title TEXT NOT NULL,
  description TEXT,
  priority TEXT CHECK(priority IN ('high', 'medium', 'low')) NOT NULL,
  completed INTEGER DEFAULT 0,
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
  completed_at DATETIME
);
```

#### Reminders Table
```sql
CREATE TABLE reminders (
  id TEXT PRIMARY KEY,
  task_id TEXT NOT NULL,
  type TEXT CHECK(type IN ('minutes', 'hourly', 'weekly', 'monthly')) NOT NULL,
  interval_value INTEGER NOT NULL,
  specific_days TEXT, -- JSON array for weekly reminders
  specific_dates TEXT, -- JSON array for monthly reminders
  next_trigger DATETIME NOT NULL,
  notification_id TEXT,
  FOREIGN KEY (task_id) REFERENCES tasks (id) ON DELETE CASCADE
);
```

### State Management

#### TaskStore (Zustand)
```typescript
interface TaskStore {
  tasks: Task[];
  loading: boolean;
  error: string | null;
  
  // Actions
  loadTasks: () => Promise<void>;
  createTask: (task: Omit<Task, 'id' | 'createdAt'>) => Promise<void>;
  updateTask: (id: string, updates: Partial<Task>) => Promise<void>;
  deleteTask: (id: string) => Promise<void>;
  toggleTaskCompletion: (id: string) => Promise<void>;
  clearError: () => void;
}
```

### Form Validation

#### Task Form Schema (Zod)
```typescript
const taskFormSchema = z.object({
  title: z.string().min(1, 'Title is required').max(100, 'Title too long'),
  description: z.string().max(500, 'Description too long').optional(),
  priority: z.enum(['high', 'medium', 'low']),
  reminders: z.array(z.object({
    type: z.enum(['minutes', 'hourly', 'weekly', 'monthly']),
    interval: z.number().min(1),
    specificDays: z.array(z.number().min(0).max(6)).optional(),
    specificDates: z.array(z.number().min(1).max(31)).optional(),
  })).optional(),
});

type TaskFormData = z.infer<typeof taskFormSchema>;
```

## Error Handling

### Database Errors
- Connection failures: Retry with exponential backoff
- Schema errors: Provide migration path
- Constraint violations: Show user-friendly error messages

### Notification Errors
- Permission denied: Guide user to settings
- Scheduling failures: Fallback to in-app reminders
- Invalid notification data: Log error and skip notification

### Validation Errors
- Empty task titles: Prevent submission with clear messaging
- Invalid reminder configurations: Provide input validation
- Date/time errors: Use date picker validation

## Testing Strategy

### Unit Tests
- Database operations (CRUD functions)
- Notification scheduling logic
- Date/time utility functions
- Form validation functions

### Integration Tests
- Task creation flow with reminders
- Task completion and notification cancellation
- Database migration scenarios
- Notification permission handling

### Component Tests
- Task list rendering and interactions
- Form submission and validation
- Navigation between screens
- Empty state displays

### End-to-End Tests
- Complete task lifecycle (create → remind → complete → delete)
- Notification delivery and interaction
- App state persistence across restarts
- Offline functionality verification

## Performance Considerations

### Database Optimization
- Index on task completion status and creation date
- Limit query results with pagination for large datasets
- Use prepared statements for repeated queries

### Memory Management
- Implement task list virtualization for large datasets
- Clean up notification listeners on component unmount
- Optimize image and asset loading

### Battery Optimization
- Batch notification scheduling operations
- Use efficient date calculation algorithms
- Minimize background processing

## Security Considerations

### Data Protection
- No sensitive data encryption needed (local tasks only)
- Validate all user inputs to prevent injection
- Sanitize task content for display

### Permissions
- Request notification permissions with clear explanation
- Handle permission denial gracefully
- Provide settings navigation for permission changes

## Accessibility

### Screen Reader Support
- Semantic labels for all interactive elements
- Proper heading hierarchy
- Descriptive button and link text

### Visual Accessibility
- High contrast color scheme
- Scalable font sizes
- Touch target minimum sizes (44px)

### Motor Accessibility
- Swipe gestures with alternative tap options
- Adequate spacing between interactive elements
- Support for external keyboards
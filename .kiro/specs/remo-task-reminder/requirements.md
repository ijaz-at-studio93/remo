# Requirements Document

## Introduction

REMO is a task reminder application built with Expo that allows users to create, manage, and receive reminders for their tasks. The app will use a local database for data persistence and provide flexible reminder scheduling options including minutes, hourly, weekly, and monthly intervals. Users can prioritize tasks, mark them as complete, and delete them as needed.

## Requirements

### Requirement 1

**User Story:** As a user, I want to create tasks with descriptive information, so that I can organize my work and responsibilities.

#### Acceptance Criteria

1. WHEN the user opens the task creation screen THEN the system SHALL display input fields for task title, description, and priority level
2. WHEN the user enters a task title and saves THEN the system SHALL create a new task with a unique identifier and timestamp
3. WHEN the user selects a priority level THEN the system SHALL assign the priority (high, medium, low) to the task
4. IF the user attempts to save without a title THEN the system SHALL display an error message and prevent saving

### Requirement 2

**User Story:** As a user, I want to set reminders for my tasks with different time intervals, so that I can be notified at appropriate times.

#### Acceptance Criteria

1. WHEN the user creates or edits a task THEN the system SHALL provide reminder options for minutes, hourly, weekly, and monthly intervals
2. WHEN the user selects a minute-based reminder THEN the system SHALL allow selection of 1-60 minutes
3. WHEN the user selects an hourly reminder THEN the system SHALL allow selection of 1-24 hours
4. WHEN the user selects a weekly reminder THEN the system SHALL allow selection of specific days of the week
5. WHEN the user selects a monthly reminder THEN the system SHALL allow selection of specific dates within the month
6. WHEN a reminder time is reached THEN the system SHALL send a local notification to the user

### Requirement 3

**User Story:** As a user, I want to view all my tasks in an organized list, so that I can see what needs to be done.

#### Acceptance Criteria

1. WHEN the user opens the main screen THEN the system SHALL display a list of all active tasks
2. WHEN displaying tasks THEN the system SHALL show task title, priority level, and next reminder time
3. WHEN the user has no tasks THEN the system SHALL display an empty state message
4. WHEN tasks are displayed THEN the system SHALL sort them by priority and creation date

### Requirement 4

**User Story:** As a user, I want to mark tasks as complete, so that I can track my progress and remove completed items from my active list.

#### Acceptance Criteria

1. WHEN the user taps on a task completion checkbox THEN the system SHALL mark the task as completed
2. WHEN a task is marked complete THEN the system SHALL cancel any pending reminders for that task
3. WHEN a task is completed THEN the system SHALL move it to a completed tasks section or hide it from the main view
4. WHEN the user views completed tasks THEN the system SHALL display completion timestamp

### Requirement 5

**User Story:** As a user, I want to delete tasks that are no longer needed, so that I can keep my task list clean and relevant.

#### Acceptance Criteria

1. WHEN the user performs a delete action on a task THEN the system SHALL prompt for confirmation
2. WHEN the user confirms deletion THEN the system SHALL permanently remove the task from the database
3. WHEN a task is deleted THEN the system SHALL cancel any pending reminders for that task
4. WHEN a task is deleted THEN the system SHALL update the task list immediately

### Requirement 6

**User Story:** As a user, I want to edit existing tasks, so that I can update information or modify reminders as my needs change.

#### Acceptance Criteria

1. WHEN the user taps on a task THEN the system SHALL open the task editing screen
2. WHEN editing a task THEN the system SHALL allow modification of title, description, priority, and reminder settings
3. WHEN the user saves changes THEN the system SHALL update the task in the database
4. WHEN reminder settings are changed THEN the system SHALL reschedule notifications accordingly

### Requirement 7

**User Story:** As a user, I want my tasks to be stored locally on my device, so that I can access them without an internet connection.

#### Acceptance Criteria

1. WHEN the app is first launched THEN the system SHALL initialize a local database
2. WHEN tasks are created, updated, or deleted THEN the system SHALL persist changes to the local database
3. WHEN the app is reopened THEN the system SHALL load all tasks from the local database
4. WHEN the device is offline THEN the system SHALL continue to function with full task management capabilities

### Requirement 8

**User Story:** As a user, I want to receive notifications for my task reminders, so that I don't forget important tasks.

#### Acceptance Criteria

1. WHEN the app is installed THEN the system SHALL request notification permissions from the user
2. WHEN a reminder time is reached THEN the system SHALL display a local notification with the task title
3. WHEN the user taps on a notification THEN the system SHALL open the app and navigate to the specific task
4. WHEN the app is in the background THEN the system SHALL still trigger scheduled notifications
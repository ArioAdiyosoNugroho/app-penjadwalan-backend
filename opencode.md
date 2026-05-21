# OPENCODE.md

## PROJECT NAME
Smart Scheduler & Todo App

---

# PROJECT DESCRIPTION

A modern scheduling and todo application with calendar management,
daily planner, reminders, recurring events, and export features.

Backend uses Laravel API.
Frontend can use React or Flutter.

---

# MAIN FEATURES

- Authentication
- Calendar Scheduling
- Todo List
- Reminder Notification
- Recurring Schedule
- Range Schedule
- Export PDF/Excel
- Dashboard Analytics
- Drag and Drop Calendar

---

# BACKEND STACK

- Laravel 12
- Laravel Sanctum
- MySQL
- Laravel Queue
- Laravel Scheduler
- DomPDF
- Laravel Excel

---

# FRONTEND STACK

Recommended:
- React
- TailwindCSS
- FullCalendar
- Axios
- Zustand

Optional:
- Flutter Mobile App

---

# DATABASE TABLES

## users
- id
- name
- email
- password
- avatar
- timezone

## categories
- id
- user_id
- name
- color
- icon

## events
- id
- user_id
- category_id
- title
- slug
- description
- location
- start_date
- end_date
- start_time
- end_time
- is_all_day
- is_range
- repeat_type
- repeat_until
- priority
- status
- color

## todos
- id
- user_id
- category_id
- title
- description
- due_date
- due_time
- priority
- status
- is_completed
- completed_at

## reminders
- id
- user_id
- event_id
- todo_id
- remind_at
- type
- is_sent

## notifications
- id
- user_id
- title
- message
- type
- is_read

## exports
- id
- user_id
- type
- file_path
- start_date
- end_date

---

# API ENDPOINTS

## AUTH
POST /api/register
POST /api/login
POST /api/logout
GET  /api/me

## CATEGORIES
GET    /api/categories
POST   /api/categories
PUT    /api/categories/{id}
DELETE /api/categories/{id}

## EVENTS
GET    /api/events
GET    /api/events/calendar
POST   /api/events
GET    /api/events/{id}
PUT    /api/events/{id}
DELETE /api/events/{id}

## TODOS
GET    /api/todos
POST   /api/todos
PUT    /api/todos/{id}
DELETE /api/todos/{id}
PATCH  /api/todos/{id}/complete

## EXPORT
POST /api/export/pdf
POST /api/export/excel

---

# BUSINESS FLOW

1. User login/register
2. User opens dashboard
3. User creates schedule or todo
4. System saves event
5. Reminder scheduled
6. Notification sent
7. User can export schedules

---

# CODING STYLE

- Clean Architecture
- Service Repository Pattern
- API Resource Response
- Form Request Validation
- Use UUID if needed
- Use Laravel Policy for authorization

---

# IMPORTANT RULES

- Every event belongs to one user
- User only accesses their own data
- Reminder runs using Laravel Scheduler
- Export must support PDF and Excel
- API response must use JSON format

---

# FUTURE FEATURES

- AI Smart Scheduler
- Google Calendar Sync
- Team Collaboration
- Shared Calendar
- Realtime Notification
- Mobile Push Notification

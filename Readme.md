# Event Booking System

A full-stack Event Booking System that allows users to explore upcoming events, search for events based on different criteria, book tickets, and manage their bookings.

The application also provides administrative capabilities to create, update, delete events, and manage available ticket inventory.

The project is developed using a Test-Driven Development (TDD) approach, following clean architectural principles and separation of concerns.

---

## Tech Stack

### Backend
- Java 21
- Spring Boot
- Spring Security
- Spring Data JPA
- Hibernate
- PostgreSQL (Supabase)
- Gradle (Groovy DSL)
- JUnit 5
- Mockito
- Spring Boot Test

### Frontend
- To be updated

### Database
- PostgreSQL
- Supabase (Managed PostgreSQL Database)

### Development Practices
- Test-Driven Development (TDD)
- Layered Architecture
- RESTful API Design
- Git Version Control
- AI-Assisted Development

---

## Project Structure

```text
event-booking-system/
│
├── backend/
│   └── Spring Boot application
│
├── frontend/
│   └── Frontend application
│
├── .gitignore
│
└── README.md
```

---

## Core Features

### Authentication and Authorization
- User registration.
- User login.
- Role-based access control.
- Protected API endpoints.
- Admin-only event management operations.

### Event Management
- Create new events (Admin only).
- Retrieve all upcoming events.
- Search events using:
  - Event name
  - Venue
  - Category
  - Date range
  - Price range
- Update existing events (Admin only).
- Delete events (Admin only).
- Add additional seats to existing events (Admin only).

### Booking Management
- Book tickets for upcoming events.
- Automatically decrease available seats after successful booking.
- View bookings belonging to the authenticated user.
- Cancel bookings before the event starts.
- Automatically restore available seats after successful cancellation.

---

## Business Rules

The application enforces the following business constraints:

1. Every event must have a unique event code.
2. Ticket quantity must be a positive whole number.
3. A booking cannot exceed the available seat capacity.
4. Events that have already started cannot be booked.
5. Every successful booking must maintain a record of:
   - User
   - Event
   - Number of tickets
   - Total booking price
   - Booking timestamp
   - Booking status
6. Only the user who created a booking can cancel it.
7. Bookings can only be cancelled before the event starts.
8. A booking cannot be cancelled more than once.
9. Cancelled tickets must be returned to the event's available seat inventory.
10. The booking price must reflect the ticket price at the time of booking.

---

## API Endpoints

### Authentication

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/auth/register` | Register a new user |
| POST | `/api/auth/login` | Authenticate a user |

### Events

| Method | Endpoint | Description | Authorization |
|---|---|---|---|
| POST | `/api/events` | Create an event | Admin |
| GET | `/api/events` | Retrieve upcoming events | Authenticated |
| GET | `/api/events/search` | Search events | Authenticated |
| PUT | `/api/events/{id}` | Update an event | Admin |
| DELETE | `/api/events/{id}` | Delete an event | Admin |
| POST | `/api/events/{id}/book` | Book event tickets | Authenticated |
| POST | `/api/events/{id}/add-seats` | Add event seats | Admin |

### Bookings

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/bookings/me` | Retrieve logged-in user's bookings |
| POST | `/api/bookings/{id}/cancel` | Cancel a booking |

---

## Getting Started

Follow these instructions to set up the project locally.

### Prerequisites

Ensure the following tools are installed:

- Java 21
- Git
- Node.js and npm (frontend)
- PostgreSQL or a Supabase account

### 1. Clone the Repository

```bash
git clone <repository-url>
```

Navigate into the project:

```bash
cd event-booking-system
```

### 2. Backend Setup

Navigate to the backend directory:

```bash
cd backend
```

Configure the application properties with your PostgreSQL database credentials.

The backend uses Spring Boot and Gradle.

Run the application:

**Windows:**

```bash
.\gradlew.bat bootRun
```

**Linux/macOS:**

```bash
./gradlew bootRun
```

The backend will run on:

```text
http://localhost:8090
```

### 3. Frontend Setup

Navigate to the frontend directory:

```bash
cd frontend
```

Install dependencies:

```bash
npm install
```

Start the development server:

```bash
npm run dev
```

The frontend URL will depend on the configured development server.

---

## Database Configuration

The application uses PostgreSQL as its relational database, hosted through Supabase.

Database credentials should be configured using environment variables rather than committed directly to the repository.

Example configuration:

```properties
spring.datasource.url=${DB_URL}
spring.datasource.username=${DB_USERNAME}
spring.datasource.password=${DB_PASSWORD}
```

Create a local environment configuration before running the backend.

**Never commit database credentials, API keys, or other sensitive configuration values.**

---

## Testing Strategy

This project follows **Test-Driven Development (TDD)**.

Development follows the Red-Green-Refactor cycle:

1. **Red:** Write a test that initially fails.
2. **Green:** Implement the minimum functionality required to pass the test.
3. **Refactor:** Improve the implementation while keeping all tests passing.

Testing will cover:

- Controller layer tests.
- Service layer unit tests.
- Repository layer tests.
- Authentication and authorization tests.
- Booking and cancellation business logic.
- Event inventory management.
- Validation and exception handling.
- Integration tests for critical application workflows.

Run backend tests using:

```bash
./gradlew test
```

---

## Screenshots

Screenshots of the completed application will be added here.

### Application Dashboard

<!-- Add dashboard screenshot here -->

### Event Listing

<!-- Add event listing screenshot here -->

### Event Booking

<!-- Add booking screenshot here -->

### Booking Management

<!-- Add booking management screenshot here -->

---

## My AI Usage

AI tools were used during the development of this project as development assistants.

### AI Tools Used

- **ChatGPT:** Used for backend architecture discussions, database design reviews, folder structure planning, and understanding implementation approaches.
- **[Add other tools if used]:** Describe their purpose here.

### How AI Was Used

AI assistance was used for:

- Brainstorming and reviewing the application architecture.
- Evaluating database relationships and constraints.
- Planning REST API endpoints and request/response structures.
- Identifying potential edge cases in booking and cancellation workflows.
- Understanding and improving test cases.
- Debugging implementation issues.
- Reviewing code quality and suggesting refactoring opportunities.

AI-generated suggestions were reviewed, evaluated, and adapted before being incorporated into the application.

### Reflection on AI Usage

Using AI tools helped accelerate the initial planning and development process by providing alternative architectural perspectives, identifying potential edge cases, and assisting with debugging.

However, AI-generated code and suggestions were not treated as automatically correct. Implementation decisions, business logic, and test results were reviewed and validated during development.

AI was used as a development assistant rather than a replacement for understanding the underlying concepts and implementation.

---

## Development Approach

The project follows these principles:

- Test-Driven Development.
- Separation of concerns.
- Controller-Service-Repository architecture.
- RESTful API conventions.
- Database normalization and relational integrity.
- Secure authentication and authorization.
- Meaningful Git commits.
- Maintainable and readable code.

---

## Author

Developed as part of a software engineering assessment.

---
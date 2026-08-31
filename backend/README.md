# ExpenseTracker Backend

Spring Boot 3.2 REST API powering the ExpenseTracker application.

## Tech Stack

- **Java 17** + **Spring Boot 3.2.5**
- **MySQL 8.0** with JPA/Hibernate
- **Spring Security** + JWT authentication
- **OpenPDF** for PDF export
- **Spring Mail** for password reset emails
- **Lombok** for boilerplate reduction

## Quick Start

### Prerequisites
- Java 17+
- Maven 3.8+
- MySQL 8.0+

### Setup

```bash
# 1. Configure environment
cp .env.example .env
# Edit .env with your database credentials and JWT secret

# 2. Start MySQL and create the database
mysql -u root -p -e "CREATE DATABASE IF NOT EXISTS expensedb;"

# 3. Run the server
mvn spring-boot:run
```

Server starts at `http://localhost:8080`.

## Project Structure

```
src/main/java/com/expensetracker/
├── ExpenseTrackerApplication.java    # Main entry point
├── config/
│   ├── CorsConfig.java              # CORS configuration (env-based)
│   └── SecurityConfig.java          # Spring Security + JWT setup
├── controller/
│   ├── AuthController.java          # Login, register, password reset
│   ├── TransactionController.java   # CRUD for transactions
│   ├── AnalyticsController.java     # Charts & summary data
│   ├── BudgetController.java        # Budget management
│   ├── SavingsController.java       # Savings goals
│   ├── ForumController.java         # Community forum
│   ├── ProfileController.java       # User profile
│   ├── ExportController.java        # CSV/PDF export
│   └── SuggestionController.java    # AI suggestions
├── dto/                              # Request/Response objects
├── model/                            # JPA entities
├── repository/                       # Spring Data repositories
├── security/
│   ├── JwtAuthFilter.java           # JWT authentication filter
│   └── JwtUtil.java                 # JWT token utilities
└── service/                          # Business logic layer
```

## Database Schema

The application uses JPA with `ddl-auto=update`, so tables are auto-created. Key entities:

- **User** – Authentication & profile
- **Transaction** – Income/expense records
- **Budget / BudgetCategory** – Monthly budgets
- **SavingsGoal** – Savings targets with progress
- **ForumPost / Comment** – Community interactions

## Docker

```bash
# Build the image
docker build -t expense-tracker-api .

# Run with environment variables
docker run -p 8080:8080 \
  -e DB_URL=jdbc:mysql://host:3306/expensedb \
  -e DB_USERNAME=root \
  -e DB_PASSWORD=secret \
  -e JWT_SECRET=your-secret \
  -e CORS_ALLOWED_ORIGINS=http://localhost:5173 \
  -e SPRING_PROFILES_ACTIVE=prod \
  expense-tracker-api
```

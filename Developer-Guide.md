# Developer Guide for Middleware-Go

Welcome to the Middleware-Go Developer Guide. This document provides developers with the necessary information to set up, contribute, and maintain the project.

## Table of Contents

1. [[Setting Up the Development Environment](#setting-up-the-development-environment)](#setting-up-the-development-environment)
2. [[Project Structure](#project-structure)](#project-structure)
3. [[Coding Standards](#coding-standards)](#coding-standards)
4. [[Adding New Features](#adding-new-features)](#adding-new-features)
5. [[Testing](#testing)](#testing)
6. [[Submitting Contributions](#submitting-contributions)](#submitting-contributions)

---

## Setting Up the Development Environment

Follow these steps to set up your local development environment:

### Prerequisites
- [[Docker](https://www.docker.com/)](https://www.docker.com/) installed on your machine.
- [[Go](https://golang.org/dl/)](https://golang.org/dl/) version 1.19 or later.
- A PostgreSQL database for local development.

### Installation
1. Clone the repository:
   ```bash
   git clone https://github.com/PhantomDraven/middleware-go.git
   ```
2. Navigate to the project directory:
   ```bash
   cd middleware-go
   ```
3. Start the local development environment using Docker:
   ```bash
   docker-compose up
   ```
4. Run database migrations:
   ```bash
   go run cmd/migrate/main.go
   ```
5. Start the application locally:
   ```bash
   go run cmd/server/main.go
   ```

---

## Project Structure

The repository follows a clean and modular structure:

```
/cmd               # Entry points for the application (e.g., server, migrations)
/pkg               # Shared libraries and reusable code
/internal          # Private application code (business logic)
/configs           # Configuration files (YAML, JSON, etc.)
/docker            # Docker configurations
/api               # API specifications (OpenAPI/Swagger)
/docs              # Documentation
/migrations        # Database migration scripts
``` 

---

## Coding Standards

### General Guidelines
- Follow Go's standard code style and conventions.
- Use clear and concise naming conventions.
- Keep functions small and focused.

### Linting and Formatting
- Format code with `gofmt`:
  ```bash
  gofmt -s -w .
  ```

### Dependencies
- Use `go mod` to manage dependencies.

---

## Adding New Features

1. Create a new branch for your feature:
   ```bash
   git checkout -b feature/your-feature-name
   ```
2. Add your feature code in the relevant module or package.
3. Update tests or add new ones for your feature.
4. Document the feature in the relevant section of the `docs` folder.
5. Commit your changes with a meaningful message:
   ```bash
   git commit -m "Add [your feature name]"
   ```

---

## Testing

Middleware-Go uses `Testify` for unit and integration tests.

### Running Tests
1. Run all tests:
   ```bash
   go test ./...
   ```
2. Generate a test coverage report:
   ```bash
   go test ./... -coverprofile=coverage.out
   go tool cover -html=coverage.out
   ```

### Writing Tests
- Place test files alongside the code they test.
- Use meaningful test cases that cover edge scenarios.

---

## Submitting Contributions

### Contribution Workflow
1. Fork the repository.
2. Clone your forked repository.
3. Create a branch for your feature or bug fix.
4. Commit your changes.
5. Push your branch to GitHub:
   ```bash
   git push origin feature/your-feature-name
   ```
6. Open a pull request against the main repository.

### Pull Request Guidelines
- Provide a clear and descriptive title.
- Link related issues in the pull request description.
- Ensure all tests pass before submitting the pull request.
- Address reviewer feedback promptly.

---

For further assistance, visit the [GitHub Issues](https://github.com/PhantomDraven/middleware-go/issues) or contact the maintainers.
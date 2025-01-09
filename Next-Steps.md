# Middleware-Go Features

This document outlines all the features planned for Middleware-Go.

---

## Core Features

### Customer Management
- Implement a model to manage user accounts.
- Support secure authentication using JWT tokens.
- Include password recovery and account verification workflows.
- Allow role-based access for different user levels (e.g., admin, regular user).

### API Endpoints Configuration
- Users can create and configure API endpoints through a web interface.
- **Input options**:
  - JSON data with auto-type generation from example files.
  - File uploads.
  - GET/POST requests with configurable authentication.
  - Scheduled inputs (e.g., periodic SFTP file retrieval).
- **Output options**:
  - Configurable parameters and data structures.
  - Support for on-demand outputs.

### Namespaces
- Organize endpoints under namespaces for better management.
- Each endpoint is associated with a namespace.

### Data Processing
- Provide regex-based input validation.
- Apply string processing with prefix/suffix rules.
- Allow concatenation of attributes and custom numbering logic.

### Simulation Mode
- Replace external API calls with pre-compiled files for testing purposes.
- Enable simulations directly in the endpoint configuration.

### API Gateway Mode
- Enable API Gateway Mode per endpoint.
- Configure scheduled inputs and on-demand outputs.
- Include advanced routing and data manipulation.

---

## Monitoring and Alerts

### Resource Monitoring
- Track resource usage for traffic, space, and processing limits.
- Display resource metrics in real-time on a dashboard.

### Alert System
- Trigger notification for completed or failed jobs.
- Trigger alerts when resource usage approaches defined thresholds.
- **Notification options**:
  - Email alerts.
  - Webhook notifications.

---

## Development and Extensibility

### Extensible API Management
- Provide a modular structure to allow easy addition of new features.
- Support OpenAPI specifications for endpoint documentation.

### Testing and Debugging
- Include a test coverage dashboard.
- Enable logging and debugging tools for endpoint execution.


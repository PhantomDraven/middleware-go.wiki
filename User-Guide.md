# User Guide for Middleware-Go

Welcome to the Middleware-Go User Guide. This document provides instructions on how to use the various features of Middleware-Go effectively.

## Table of Contents

1. [Getting Started](#getting-started)
2. [Configuring API Endpoints](#configuring-api-endpoints)
3. [Managing Alerts](#managing-alerts)
4. [Using the Credit System](#using-the-credit-system)
5. [Customer Management](#customer-management)
6. [Advanced Features](#advanced-features)

---

## Getting Started

Middleware-Go is a middleware solution that allows users to create and manage custom API endpoints with advanced processing capabilities. Follow the [Quick Start](../README.md#quick-start) section in the main repository to install and set up the environment.

---

## Configuring API Endpoints

### Creating a Namespace

1. Log in to your Middleware-Go dashboard.
2. Navigate to the **Namespaces** section.
3. Click on **Create New Namespace**.
4. Define the namespace details:
   - Name
   - Description (optional)
5. Save the namespace to organize your API endpoints.

### Creating an Endpoint

1. Log in to your Middleware-Go dashboard.
2. Navigate to the **API Endpoints** section.
3. Click on **Create New Endpoint**.
4. Define the endpoint details:
   - Name
   - HTTP Method (GET, POST, etc.)
   - Input Parameters (JSON, file upload, etc.)
   - Output Configuration


### Input Parameter Configuration

- Upload an example JSON file to auto-generate the expected input types.
- Specify optional/required fields and default values.

### Data Processing Rules

- Add regex patterns for input validation.
- Define prefix/suffix rules for string processing.
- Configure attribute concatenations and numbering logic.

### Deploying API Endpoints

- Create and configure API endpoints directly through the web interface.
- Save the endpoint to make it live and accessible.

---

## Managing Alerts

### Setting Up Alerts

1. Navigate to the **Alerts** section.
2. Set thresholds for:
   - Traffic usage
   - Space usage
   - Processing capacity
3. Choose notification methods:
   - Email
   - Webhook

### Viewing and Resolving Alerts

- Monitor active alerts in the dashboard.
- Take action by either reducing usage or adding credit.

---

## Using the Credit System

### Adding Credits

1. Go to the **Credit Management** section.
2. View your current balance.
3. Click on **Add Credit** and choose a payment method.
4. Confirm the transaction.

### Enabling Automatic Payments

- Toggle the **Auto-Top-Up** option to avoid service interruptions.

---

## Customer Management

### Creating an Account

1. Navigate to the registration page.
2. Fill in the required details:
   - Name
   - Email
   - Password
3. Verify your account via the email link.

### Logging In

- Use your email and password to log in to the Middleware-Go dashboard.

### Managing Profiles

- Update personal details and security settings in the **Profile** section.
- Assign roles and permissions if you are an admin.

---

## Advanced Features

### API Gateway Mode

- The API Gateway Mode is available for every endpoint.
- Configure on-demand outputs and scheduled inputs (GET/POST or SFTP) per endpoint.
- Manage Gateway Mode settings directly in the endpoint configuration screen.

### Simulation

- Use the **Simulation** feature to replace external API calls with pre-compiled files for testing.

---

For additional support, visit our [GitHub Issues](https://github.com/PhantomDraven/middleware-go/issues) or contact the support team.

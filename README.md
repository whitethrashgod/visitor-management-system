# WhatsApp-Based Visitor Management System

A WhatsApp-based Visitor Management System (VMS) that helps automate communication between security guards and residents during visitor entry approval.

The application uses a Node.js and Express backend, the WhatsApp Cloud API, and Microsoft SQL Server to manage visitor requests and approval updates.

## Project Overview

In a residential society, security guards need to contact residents before allowing visitors to enter. This project streamlines that process through WhatsApp.

### How It Works

1. The security guard initiates the visitor-registration process through WhatsApp.
2. The system collects the visitor's details and the flat/unit number.
3. The backend validates the resident/unit information using the database.
4. The resident receives a WhatsApp message asking them to approve or deny the visitor's entry.
5. The resident's decision is processed by the backend.
6. The visitor request status is updated, and the security guard is notified.

## Key Features

- WhatsApp-based visitor registration workflow.
- Resident/unit validation through the database.
- Resident approval and denial workflow.
- WhatsApp messaging through the Meta WhatsApp Cloud API.
- Webhook integration for receiving WhatsApp events.
- REST API routes for visitor-request operations.
- Microsoft SQL Server database integration.
- Swagger UI for API documentation.
- Health-check endpoint for basic service monitoring.

## Technology Stack

| Area | Technology |
|---|---|
| Runtime | Node.js |
| Backend framework | Express.js |
| Messaging | Meta WhatsApp Cloud API |
| Webhook integration | Meta Webhooks |
| HTTP requests | Axios |
| Database | Microsoft SQL Server |
| Database connectivity | `mssql` |
| API documentation | Swagger UI, `swagger-jsdoc` |
| Configuration | dotenv |
| Development utility | Nodemon |
| Cloud database hosting | AWS RDS |
| Application hosting | AWS EC2 (Amazon Linux) |
| Process management | PM2 |
| Reverse proxy / HTTPS | Nginx, Certbot |
| Version control | Git and GitHub |

## Repository Structure

The repository is organised into modules for routes, controllers, services, database access, and repositories.

```text
visitor-management-system/
├── controllers/
├── database/
├── repositories/
├── routes/
├── services/
├── .gitignore
├── package.json
├── package-lock.json
├── server.js
├── swagger.js
└── test.js
```

## Getting Started

### Prerequisites

Before running the project locally, make sure you have:

- Node.js and npm installed.
- Access to a Microsoft SQL Server database.
- A Meta Developer app with WhatsApp Cloud API configured.
- The required WhatsApp and database configuration values.

### 1. Clone the repository

```bash
git clone https://github.com/whitethrashgod/visitor-management-system.git
cd visitor-management-system
```

### 2. Install dependencies

```bash
npm install
```

### 3. Configure environment variables

Create a `.env` file in the project root and add the configuration values required by the application.

These typically include:

- WhatsApp Cloud API access token.
- WhatsApp phone number ID and other required Meta identifiers.
- WhatsApp webhook verification configuration.
- Microsoft SQL Server host, database, username, and password.

Use the exact variable names expected by the source code. Do not commit your `.env` file or publish access tokens, passwords, database credentials, or other secrets.

### 4. Start the application

For normal execution:

```bash
npm start
```

For development with automatic restarts:

```bash
npm run dev
```

The Express server is configured to listen on port `3000`.

## Available Application Paths

The following paths are mounted by the Express application:

| Path | Purpose |
|---|---|
| `/` | Basic application status message |
| `/health` | Health-check response |
| `/webhook` | WhatsApp webhook routes |
| `/requests` | Visitor-request routes |
| `/api-docs` | Swagger API documentation |

For a local instance, open:

- Application: `http://localhost:3000/`
- Health check: `http://localhost:3000/health`
- API documentation: `http://localhost:3000/api-docs`

The exact operations and request formats are defined in the route files and Swagger specification.

## Deployment Overview

The application was deployed on an AWS EC2 instance running Amazon Linux. Microsoft SQL Server was hosted using AWS RDS.

The deployment setup included:

- PM2 to manage the Node.js application process.
- Nginx as a reverse proxy.
- Certbot to configure HTTPS.
- A DuckDNS domain for the public application endpoint.
- Environment variables for application credentials and database configuration.

Deployment configuration and credentials are environment-specific and are not included in this repository.

## API Documentation and Testing

Swagger UI is configured at:

```text
/api-docs
```

Postman can also be used to test the application's API routes and validate request/response behaviour.

## Security Notes

- Keep `.env` files and all credentials private.
- Never commit WhatsApp access tokens, database passwords, or private keys.
- Use environment variables for sensitive configuration.
- Restrict database and server access to trusted sources.
- Before deploying, verify that webhook configuration and HTTPS are correctly set up.

## Project Status

This repository contains the WhatsApp-based visitor registration and resident approval workflow, along with backend routes, database integration, and API documentation.

Some capabilities may depend on the Meta WhatsApp Cloud API configuration and the permissions/test-recipient restrictions of the connected WhatsApp account.

## Future Enhancements

Potential improvements include:

- Visitor photo capture and storage.
- QR-based visitor passes.
- Resident and security dashboards.
- Visitor analytics and reports.
- Support for multiple buildings or societies.
- Email or SMS notifications.
- Configurable approval timeouts.
- Interactive WhatsApp approval and denial buttons.
- Role-based authentication and access management.

## Author

**Repository:** [whitethrashgod/visitor-management-system](https://github.com/whitethrashgod/visitor-management-system)

---

*This project was developed as a practical implementation of a WhatsApp-based visitor approval workflow.*

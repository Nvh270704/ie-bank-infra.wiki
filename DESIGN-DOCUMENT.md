# Introduction
## Product Description
The IE Bank Corporation's bank account management system is undergoing an upgrade to introduce new features that enhance user experience and improve data management. This development focuses on extending the web application’s capabilities to meet the bank’s business needs, regulatory requirements, and scalability goals. The upgrade addresses gaps in the current system, particularly the addition of the "country" field, improved testing and security, and better deployment practices.

The primary objectives of this software project are:

To provide a user-friendly homepage.
To add the ability for users to enter and manage the country field for bank accounts.
To enhance overall system reliability, maintainability, and security through improved testing and automated deployment.
To implement a User Acceptance Testing (UAT) environment for testing features before production deployment.

### Key Features:

Addition of a new country field for account creation.
Introduction of a homepage for easier navigation.
Improved security with encryption in transit and at rest, as well as OAuth-based user authentication.
Automated deployment pipelines using GitHub Actions integrated with Azure.
Infrastructure as code (IaC) for easier management of cloud resources.

# Assumptions and Constraints
## Assumptions

The required software platforms (Azure, Node.js, Vue.js, Python, PostgreSQL) and infrastructure will be available and functional throughout the project.
All personnel involved (developers, testers, business analysts) possess the necessary technical skills.
An Azure subscription will be available and affordable for the project duration.
The system's existing codebase is free from significant bugs that could hinder progress.
Required equipment and development tools are accessible for use across different environments.

## Constraints

The system must comply with industry standards for data security and regulatory compliance, including GDPR.
Frontend development must use Vue.js, and backend development must use Flask (Python).
Deployment is restricted to Azure App Services and Azure PostgreSQL databases.
Project timelines are strictly defined, with the final delivery scheduled for October 14, 2024.
The system should be cost-effective, using the affordable B1 Azure App Service Plan for infrastructure.

# General System Description

## System Context
The IE Bank Account Management System allows users to manage bank accounts through a Model-View-Controller (MVC) architecture. The system consists of:

Frontend (Vue.js): A user interface where users can create, update, and delete bank accounts.
Backend (Flask): Provides RESTful APIs for operations such as account creation and updates.
Database (PostgreSQL): Stores all account information, including the new country field.

## Infrastructure Architecture Design
The system is hosted on Microsoft Azure, with separate deployments for development, UAT, and production environments. Each environment includes:

Azure App Service: Hosts both the frontend and backend.
Azure PostgreSQL: Stores bank account data, configured for high availability.
Azure Application Insights: Monitors system performance and logs errors.

## Environments Design:

Local Development Environment: Uses SQLite for testing, Vue.js for the frontend, and Flask for the backend.
Cloud Development Environment: Hosted on Azure with PostgreSQL as the database.
User Acceptance Testing (UAT): A production-like environment used for validating functionality before the final deployment.

## Release Strategy
The system follows a CI/CD pipeline using GitHub Actions. Code is first deployed to the development environment, then to UAT for testing. Upon approval, the final code is pushed to production.

# Functional Requirements
Create a new bank account with fields for name, currency, and country.
Edit account details (name, currency, country).
View all accounts, including account number and balance.
Delete an account by its unique ID.
Query accounts based on specific fields (account number, name, etc.).
Display a homepage for navigation.
Validate country field selection from a predefined list.
Ensure unique account numbers during account creation.
Encrypt sensitive data during transmission.
Log all transactions and modifications for auditing.
Provide user-friendly error messages.
Handle 500 concurrent users without performance degradation.
Support for RESTful API integration.
Automated testing of HTTP methods (GET, POST, PUT, DELETE).
Dynamically load the frontend with account details.
Ensure only authorized users access account information.
Provide real-time updates to the UI.
Implement form validation for all input fields.
Handle system failures with auto-scaling.
Ensure compliance with banking industry regulations.

# Non-functional Requirements
Security

All sensitive data must be encrypted (TLS/SSL).
OAuth-based authentication for access control.
API requests should be validated for security.
Securely store credentials using Azure Key Vault.
Implement network security rules to limit database access.

## Availability and Reliability

The system must maintain 99.9% uptime.
Azure autoscaling should handle traffic spikes.
Regular system health checks and load testing.
Maintenance should occur outside of peak hours.
Backup mechanisms to restore lost data.

## Recoverability

Daily backups of all critical data.
Disaster recovery plans with a 30-minute recovery time.
Geographic redundancy for the database.
Failover mechanisms for application failure.
Automated system alerts for critical failures.

## Business Continuity

Redundant systems to ensure service during failures.
Data replication across regions for resilience.
Regular disaster recovery drills.
Clear communication protocols during downtime.
24-hour service restoration after major incidents.

## Cost Management

Autoscaling to minimize idle costs.
Regular cost monitoring with alerts for overruns.
Use Azure Reserved Instances to lower hosting costs.
Limit resources in non-production environments.
Optimize the usage of Azure resources based on demand.

## System Maintenance and Support
Real-time monitoring with Azure Monitor.
Apply security patches within 48 hours of release.
Regularly review logs to detect potential security threats.
Provide comprehensive system documentation for developers.
Ensure a 24-hour response time for any production issues.

# Software Modeling

## Use Case and Sequential Model

Register User: A user registers for a bank account, entering their name, password, and country details.
Create Account: A user creates an account by providing name, currency, and country.
Edit Account: A user edits the account information, updating details like name and currency.

## Entity Relationship Diagram

A diagram depicting the relationships between users, accounts, transactions, and countries will be included.

## Data Flow Diagram

A diagram showing the flow of data between the frontend, backend, and database will be included.

# Software Quality Assurance (SQA) Requirements

### Test Plan The testing plan includes:

Unit Testing: Verifying each individual component (backend functions, APIs).
Functional Testing: Testing the complete system for expected behavior.
Integration Testing: Ensuring smooth interaction between frontend, backend, and database.
Load Testing: Testing system performance under heavy load.
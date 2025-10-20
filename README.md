# airbnb-clone-project
# Airbnb Clone Project
📘 ## Project Overview
Airbnb Clone Project
📘 Project Overview

The Airbnb Clone Project aims to recreate core features of the Airbnb platform — including user management, property listings, bookings, reviews, and payments — to understand full-stack web development practices and Agile teamwork.

Goals:

Build a scalable, secure, and maintainable booking platform.

Apply modern web development tools and methodologies.

Practice real-world collaboration between business, design, and technical teams.

Tech Stack (high-level): Django (backend), PostgreSQL (database), GraphQL (API), React (frontend), Docker (deployment), and GitHub Actions (CI/CD).

# Team Roles
1. Business Analyst (BA)

Understands customer workflows, gathers requirements, and translates them into technical tasks. Ensures alignment between the client’s business goals and the development team’s output.

2. Product Owner (PO)

Defines and maintains the product vision, prioritizes the backlog, and ensures the final product meets user and business needs.

3. Project Manager (PM)

Oversees timelines, deliverables, and team communication. Ensures the project is delivered on time, within budget, and aligned with stakeholder expectations.

4. UI/UX Designer

Designs user-friendly interfaces and intuitive user experiences through wireframes, prototypes, and usability testing.

5. Software Architect

Designs the high-level system architecture, selects appropriate technologies, and enforces code quality standards.

6. Backend Developer

Implements the server-side logic, database schema, and APIs. Ensures performance, scalability, and data integrity.

7. Frontend Developer

Builds responsive, accessible user interfaces using React and connects them to the backend via GraphQL.

8. QA Engineer

Ensures all functionalities meet requirements through manual and automated testing (functional, usability, performance, and security tests).

9. Test Automation Engineer

Develops automated test scripts to streamline regression and integration testing for faster feedback.

10. DevOps Engineer

Builds and manages CI/CD pipelines, configures environments, and automates deployments for reliability and scalability.

# Technology Stack
Technology	Purpose
Django	Web framework for building REST/GraphQL APIs and backend logic.
PostgreSQL	Relational database used for managing structured data such as users, bookings, and payments.
GraphQL	Query language for efficient and flexible communication between frontend and backend.
React	JavaScript library for building dynamic, interactive user interfaces.
Docker	Containerization platform to ensure consistent environments and simplify deployment.
GitHub Actions	Automates testing and deployment through CI/CD workflows.
Nginx	Serves as a reverse proxy and load balancer for production.
🗄️ Database Design
Entities and Fields

User

id (PK)

name

email

password_hash

role (guest, host, admin)

Property

id (PK)

owner_id (FK → User)

title

description

price_per_night

location

Booking

id (PK)

property_id (FK → Property)

guest_id (FK → User)

start_date

end_date

status (confirmed, cancelled)

Review

id (PK)

user_id (FK → User)

property_id (FK → Property)

rating (1–5)

comment

Payment

id (PK)

booking_id (FK → Booking)

amount

payment_status

timestamp

Relationships

A user can own multiple properties.

A property can have many bookings and reviews.

Each booking is linked to one property and one guest.

Each booking has one associated payment.

# Feature Breakdown

User Management

Registration, login, and role-based access control for guests and hosts.

Property Management

Hosts can list, edit, and delete their properties.

Booking System

Guests can browse properties, make bookings, and manage reservations.

Review System

Guests can leave reviews and ratings for properties they’ve stayed in.

Payment Processing

Secure checkout and integration with mock or real payment gateways.

Admin Dashboard

Admins can manage users, listings, and overall system analytics.

# API Security
Key Security Measures

Authentication: JWT-based authentication to verify user identity.

Authorization: Role-based access (admin, host, guest).

Rate Limiting: Prevents abuse and brute-force attacks.

Data Encryption: HTTPS and password hashing (bcrypt).

Input Validation: Prevents SQL injection and XSS attacks.

Why Security Matters

User Data Protection: Ensures privacy and compliance with regulations.

Payment Security: Prevents fraud and data breaches.

System Integrity: Protects the platform from unauthorized access and misuse.

# CI/CD Pipeline

CI/CD (Continuous Integration and Continuous Deployment) automates building, testing, and deployment, ensuring stable and reliable releases.

Tools Used

GitHub Actions: Automate build and test workflows on each push.

Docker: Packages the app for consistent deployment.

AWS / Render / Vercel: For hosting and auto-deployment.

Pipeline Overview

Code pushed to GitHub triggers CI pipeline.

Tests and linting run automatically.

Docker image built and deployed to staging or production environment.

Notifications sent to team channels (e.g., Slack).




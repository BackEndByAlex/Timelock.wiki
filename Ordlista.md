## Glossary for the Timelock Project

**API (Application Programming Interface)**\
Interface that defines how different software components communicate with each other. Timelock uses RESTful APIs for communication between frontend and backend services.

**Auth-service**\
Microservice in Timelock that handles user authentication, registration, login, password reset, and feedback functionality.

**Authentication**\
Process for verifying a user's identity, usually through username and password or other secure methods like OAuth2.

**Authorization**\
Process that determines which resources or functions an authenticated user has access to.

**Backend**\
Server side of the application that handles business logic, data processing, and communication with databases. In Timelock, the backend consists of auth-service and password-service.

**CORS (Cross-Origin Resource Sharing)**\
Security mechanism that allows web applications to make requests to domains other than the one serving the web page.

**CSRF (Cross-Site Request Forgery)**\
Security attack where a user is tricked into performing unwanted actions on a web application where they are authenticated. Protected against with CSRF tokens.

**Controller**\
Component that handles HTTP requests and responses, and coordinates between routes and services in **MVC architecture**.

**Database**\
System for storing and organizing data. Timelock uses MongoDB for flexible document storage.

**Deployment**\
Process for distributing and installing the application in production environment, through Docker containers.

**Endpoint**\
Specific URL and HTTP method that defines an available API operation, e.g., `POST /api/v1/auth/login`.

**Express.js**\
Minimalist web framework for Node.js used to build web applications and APIs.

**Frontend**\
Client side of the application that the user interacts with, contains user interface and presentation logic.

**Frontend-app**\
Microservice in Timelock that handles the user interface, views, and client logic for the entire system.

**Hash**\
One-way cryptographic function that transforms data into a fixed-length string, used for secure password storage.

**HTTP (HyperText Transfer Protocol)**\
Protocol for communication between web clients and servers, fundamental for web APIs.

**JWT (JSON Web Token)**\
Open standard for secure transfer of information between parties as JSON objects, used for authentication in Timelock.

**Password History**\
Functionality that saves previous versions of passwords to track changes and enable recovery.

**Middleware**\
Software that acts as an intermediary between different system components, in Express.js functions that run between request and response.

**Microservice**\
Architecture pattern where the application is divided into small, independent services that communicate via APIs.

**MongoDB**\
NoSQL database that stores data as documents in JSON-like format, used in all Timelock services.

**Mongoose**\
Object Document Mapper (ODM) for MongoDB and Node.js that simplifies database operations.

**Node.js**\
JavaScript runtime that enables server-side JavaScript development, used for all backend services in Timelock.

**OAuth2**\
Open standard for authorization that enables secure third-party authentication, e.g., Google login.

**Password-service**\
Microservice in Timelock that handles secure storage, encryption, and management of users' passwords.

**REST (Representational State Transfer)**\
Architecture style for web services that uses HTTP methods for CRUD operations on resources.

**Route**\
Definition of how the application responds to specific client requests to a certain endpoint.

**Salt**\
Random data added to passwords before hashing to prevent rainbow table attacks.

**Service**\
Component that contains API logic and handles communication with external systems or databases, Timelock uses it to communicate with auth-service and password-service.

**Session**\
Temporary storage of user data on the server between HTTP requests to maintain user state.

**Token**\
Secure string that represents the user's authentication and authorization, used for API access.

**Timelock**\
Project name for the entire system - a password management application built with microservice architecture.

**Verification Code**\
Temporary, numeric code sent via email to verify the user's identity during sensitive operations.

**Validation**\
Process for checking that input data meets specified requirements and formats before processing.

**Winston**\
Logging library for Node.js that enables structured logging at different levels and destinations.
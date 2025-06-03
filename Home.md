# Timelock - Secure Password Management
*A password management system built with microservice architecture*
![image.png](uploads/674c640947e5f54c94dd0c8c05c08e8d/image.png)

## Project Overview
Timelock is a complete password management system developed as a demonstration project for modern web development techniques. The system consists of three microservices that together create a secure and user-friendly platform for password management.

### 🌐 Live Demo
**https://timelock.se**
Try the application directly! Register an account or log in with Google to explore all features.

---

## What is Timelock?
Timelock solves the problem of securely managing and storing passwords by offering:
* **Secure password storage** with encryption
* **Automatic password generation** for strong, unique passwords
* **Google OAuth2 integration** for smooth login
* **Password history** to track changes
* **Email verification** for secure operations

---

## System Architecture
![image.png](uploads/fc77f643bcdfc0b39a91002f99526121/image.png)

---

## Technology Stack
* **Backend:** Node.js, Express.js
* **Frontend:** EJS templates, HTML5, CSS3, JavaScript
* **Database:** MongoDB with Mongoose
* **Authentication:** JWT, Google OAuth2, bcrypt
* **Security:** CSRF protection, rate limiting
* **Deployment:** Docker, nginx, ubuntu server, hostup
* **Testing:** Vitest for unit testing
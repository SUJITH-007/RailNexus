# RailNexus – Online Railway Reservation Platform

A full-stack railway reservation platform inspired by IRCTC, built using Java Spring Boot, React.js and MySQL. RailNexus provides an integrated platform for train discovery, seat availability, passenger reservations and administrative railway management.

**Live Demo:** https://rail-nexus-mauve.vercel.app

**Backend API:** https://railnexus-8o4g.onrender.com

---

## Overview

RailNexus is a full-stack web application designed to simplify railway reservation and management operations. It provides separate interfaces for passengers and administrators, allowing users to search for trains, check availability, make reservations and manage their bookings.

The platform also includes an administrative dashboard for managing railway information, including trains, stations, coaches and users.

The application follows a frontend-backend architecture with RESTful APIs connecting the React frontend to the Spring Boot backend.

## Key Features

### Passenger Module
- User registration and authentication.
- Secure login using JWT-based authentication.
- Search trains based on source and destination stations.
- View train details and availability.
- Browse coach and seat information.
- Select available seats during booking.
- Enter passenger details and make reservations.
- View booking confirmation and PNR details.
- Access booking history.
- Manage user profile information.

### Admin Module
- Dedicated administrator login.
- Admin dashboard for railway management.
- Add, update and manage train information.
- Manage railway stations.
- Manage coaches and seat configurations.
- View and manage passenger bookings.
- View and manage registered users.
- Access administrative profile information.

### Seat Management
- Coach-based seat availability.
- Standard sleeper and AC coach configurations.
- Support for configurable seat capacities.
- Handling of blocked seats for VIP and maintenance purposes.
- Seat availability validation during booking.

## Technology Stack

| Category | Technologies |
|---|---|
| Frontend | React.js, JavaScript |
| Frontend Tooling | Vite, npm |
| Backend | Java 21, Spring Boot |
| Security | Spring Security, JWT |
| API | RESTful APIs |
| ORM | Spring Data JPA, Hibernate |
| Database | MySQL |
| Build Tool | Maven |
| Development Tools | IntelliJ IDEA, VS Code |
| Version Control | Git, GitHub |
| Frontend Deployment | Vercel |
| Backend Deployment | Render |

## Application Architecture

RailNexus follows a client-server architecture.

```text
             RAILNEXUS
                 |
       +---------+---------+
       |                   |
   React.js            Spring Boot
   Frontend              Backend
       |                   |
       |              REST APIs
       |                   |
       +-------------------+
                           |
                    Spring Security
                           |
                     Spring Data JPA
                           |
                        MySQL
```

### Project Structure

```text
RailNexus/
│
├── railnexus-backend/
│   ├── src/
│   │   └── main/
│   │       ├── java/
│   │       │   └── com/railnexus/
│   │       │       ├── config/
│   │       │       ├── controller/
│   │       │       ├── service/
│   │       │       ├── repository/
│   │       │       ├── entity/
│   │       │       ├── dto/
│   │       │       └── security/
│   │       └── resources/
│   │
│   └── pom.xml
│
├── railnexus-frontend/
│   ├── src/
│   │   ├── config/
│   │   ├── pages/
│   │   │   ├── admin/
│   │   │   ├── auth/
│   │   │   ├── booking/
│   │   │   ├── confirmation/
│   │   │   ├── home/
│   │   │   ├── passenger/
│   │   │   ├── payment/
│   │   │   ├── profile/
│   │   │   └── trains/
│   │   └── ...
│   │
│   ├── .env.production
│   └── package.json
│
└── README.md
```

*Note: The structure above is a simplified overview of the application.*

## Getting Started

Follow these instructions to run RailNexus locally.

### Prerequisites

Make sure you have installed:

- Java Development Kit (JDK) 21
- Node.js and npm
- MySQL Server
- Maven 3.9+
- Git

### 1. Clone the Repository

```bash
git clone https://github.com/SUJITH-007/RailNexus.git
```

Navigate to the project directory:

```bash
cd RailNexus
```

### 2. Backend Setup

Navigate to the backend directory:

```bash
cd railnexus-backend
```

Configure your MySQL database and update the database connection properties in the Spring Boot application configuration.

Configure your database credentials and other required application properties.

Start the backend:

```bash
mvn spring-boot:run
```

The backend runs on:

```text
http://localhost:8080
```

### 3. Frontend Setup

Open another terminal and navigate to the frontend directory:

```bash
cd railnexus-frontend
```

Install dependencies:

```bash
npm install
```

Create a `.env` file in the frontend directory:

```env
VITE_API_BASE_URL=http://localhost:8080
```

Start the frontend:

```bash
npm run dev
```

The frontend runs on:

```text
http://localhost:5173
```

## Deployment

RailNexus is deployed using the following services:

| Component | Platform |
|---|---|
| Frontend | Vercel |
| Backend | Render |
| Database | MySQL |

The frontend communicates with the deployed Spring Boot backend through REST APIs.

Production frontend configuration:

```env
VITE_API_BASE_URL=https://railnexus-8o4g.onrender.com
```

The backend CORS configuration is maintained through application environment properties to support the deployed frontend origin.

## Future Enhancements

- Integration with a real payment gateway.
- Email and SMS booking notifications.
- Real-time seat availability synchronization.
- Redis caching for frequently accessed railway data.
- Automated booking and cancellation workflows.
- Improved reporting and analytics for administrators.

## Learning Outcomes

This project provided practical experience in:

- Full-stack application development.
- Designing and integrating RESTful APIs.
- Implementing authentication and authorization.
- Database design and management using MySQL.
- Building responsive frontend interfaces.
- Integrating React applications with Spring Boot services.
- Managing source code using Git and GitHub.
- Deploying frontend and backend applications independently.

## Author

**Sujith Kumar**

Bachelor of Engineering – Information Science and Engineering

GitHub: https://github.com/SUJITH-007

---

*RailNexus – Connecting Passengers and Railways Through Technology.*

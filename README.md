# Flight Status

A full-stack flight booking and status application. The Spring Boot API manages users,
flights, tickets, authentication, and notifications, while the
[React frontend](https://github.com/vinayak0505/flight-status-react) provides the user
experience for searching flights, booking tickets, tracking progress, and receiving updates.

## Features

- User registration and login with Spring Security and JWT
- Role-based access for users and administrators
- Flight search and real-time flight status updates
- Ticket booking and ticket history
- Admin controls for flight status and gate numbers
- Firebase Cloud Messaging notifications, including while the browser tab is inactive
- Email notifications for booking confirmations and flight updates
- Kafka integration for notification processing

## Architecture

```text
React Client
     |
     | REST / JWT
     v
Spring Boot API
  |       |       |
  |       |       +--> PostgreSQL
  |       +----------> Firebase Admin SDK
  +------------------> SMTP
           |
           +----------> Kafka
```

The backend is organized around feature packages:

- `api/auth` - login, registration, JWT requests, and responses
- `api/users` - users, roles, and profile operations
- `api/flight` - flight records, status, gate updates, and repositories
- `api/ticket` - ticket creation, lookup, and seat availability
- `api/notification` - notification records and update orchestration
- `api/messaging` - Firebase subscriptions and push delivery
- `api/email` - email notification delivery
- `api/kafka` - Kafka producers and consumers
- `config` - security, CORS, JWT, and Firebase configuration

### Request flow

1. A user registers or authenticates with the `/auth` endpoints.
2. Spring Security validates the JWT and applies role-based authorization.
3. The React client lists flights or submits a booking.
4. The ticket service updates availability and booking history.
5. A flight status or gate update triggers email and Firebase notifications.
6. PostgreSQL persists users, flights, tickets, and notification data.

### Data model

- `Users` - credentials, personal information, and role
- `Flight` - flight number, route, schedule, status, gate, seats, and price
- `Ticket` - ticket data keyed by flight, user, and seat
- `Notification` - device token and notification metadata

### Authorization

- Authentication endpoints are public.
- Flight listings are public.
- Flight status and gate updates require the `ADMIN` role.
- Other application endpoints require an authenticated JWT.

## Technology stack

**Backend**

- Java 17
- Spring Boot 3
- Spring Web, Data JPA, Security, and Mail
- PostgreSQL
- JWT
- Firebase Admin SDK
- Apache Kafka

**Frontend**

- React 18
- TypeScript
- Redux Toolkit
- Sass
- Firebase Cloud Messaging

## Prerequisites

- JDK 17+
- Maven 3.8+
- PostgreSQL
- Apache Kafka
- A Gmail account or another SMTP provider
- A Firebase project and service account credential

## Backend setup

1. Clone the backend repository:

   ```bash
   git clone https://github.com/vinayak0505/FlightStatus.git
   cd FlightStatus
   ```

2. Create a PostgreSQL database and user.

3. Create `env.properties` in the project root:

   ```properties
   url=jdbc:postgresql://localhost:5432/flight_status
   db_password=your_postgresql_password
   password=your_smtp_app_password
   kafka_url=localhost:9092
   ```

4. Place the Firebase service account JSON at:

   ```text
   src/main/resources/static/firebase-spring-key.json
   ```

   Keep this credential outside source control. The repository ignores configuration
   secrets, but verify that your local Firebase credential is not committed.

5. The application configuration also expects a JKS TLS keystore at
   `src/main/resources/flight-status-spring.jks`. For local HTTP development, override
   the SSL settings from the command line:

   ```bash
   ./mvnw spring-boot:run \
     -Dspring-boot.run.arguments="--server.ssl.enabled=false"
   ```

   The API will then be available at `http://localhost:8080`.

## Frontend setup

1. Clone and enter the frontend repository:

   ```bash
   git clone https://github.com/vinayak0505/flight-status-react.git
   cd flight-status-react
   ```

2. Install dependencies:

   ```bash
   npm install
   ```

3. Create or update `.env`:

   ```text
   REACT_APP_API_BASE_URL=http://localhost:8080
   REACT_APP_BOOKING_HOURS=2
   REACT_APP_BARCODE_URL=https://barcode.tec-it.com/barcode.ashx?data=
   ```

4. Start the development server:

   ```bash
   npm start
   ```

   Open `http://localhost:3000`. Configure the Firebase web app and service worker settings
   for browser notifications as required by the frontend.

## Docker

The backend Dockerfile creates a Maven build image and runs the packaged JAR. It expects
`env.properties` in the build context:

```bash
docker build -t flight-status-api .
docker run --rm -p 8080:8080 flight-status-api
```

Mount or include the required Firebase credential and TLS configuration before starting
the container.

## Tests

Run the backend test suite:

```bash
./mvnw test
```

The current Maven test suite includes a Spring context-load test in
`src/test/java/com/vinayak/flight_status/FlightStatusApplicationTests.java`.

Run the frontend tests in watch mode:

```bash
npm test
```

Run the frontend production build:

```bash
npm run build
```

## Screenshots

### System architecture

<img width="1280" alt="Flight Status system architecture diagram" src="https://github.com/user-attachments/assets/19002570-5fa5-41e7-83de-be1f52f9ca6b">

### Flight status

<img width="1280" alt="Flight status dashboard" src="https://github.com/user-attachments/assets/79bd3f23-7237-4bd7-9535-c2e324112f32">

### Flight booking

<img width="1280" alt="Flight booking interface" src="https://github.com/user-attachments/assets/19bded42-d92c-477f-9448-4da46ee979cf">

### Tickets

<img width="1280" alt="Booked ticket management" src="https://github.com/user-attachments/assets/0d65c726-4887-4092-a954-bb06e29394d0">


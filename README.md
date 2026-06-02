# OnlineOrder

OnlineOrder is a full-stack food ordering app built from the bootcamp OnlineOrder project. It includes a Spring Boot backend, PostgreSQL database, Spring Security login/signup flow, cart APIs, and a React frontend.

## Features

- Customer signup and login
- Restaurant and menu browsing
- Add menu items to cart
- View cart and checkout
- PostgreSQL schema/data initialization
- Cart service unit tests

## Tech Stack

- Java 21
- Spring Boot
- Spring Security
- Spring Data JDBC
- PostgreSQL
- React
- Ant Design
- Docker Compose

## Run Locally

Start PostgreSQL:

```bash
docker compose up -d
```

Install and build the frontend:

```bash
npm install
npm run build
```

Run backend tests:

```bash
./gradlew test
```

Start the backend:

```bash
./gradlew bootRun
```

Open `http://localhost:8080`.

## Notes

The React build output is copied into `src/main/resources/public` so Spring Boot can serve the frontend with the backend.

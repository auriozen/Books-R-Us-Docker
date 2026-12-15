# Books-R-Us

## CWEB 2136 - Securing the API

Books-R-Us is a book management application built with
Java, Spring Boot, MySQL, Spring Security, JWT, Flyway,
and Docker.

## Security Features

- User table created using Flyway migrations
- Administrator account seeded using Flyway
- BCrypt password hashing
- Spring Security configuration
- JWT authentication
- Public book catalog
- Administrator-only POST, PUT, and DELETE requests
- Stateless authentication

## Getting Started

Clone the repository with its submodules:

    git clone --recurse-submodules https://github.com/auriozen/Books-R-Us-Docker.git
    cd Books-R-Us-Docker

Create a local environment file:

    Copy-Item .env.example .env

Generate a JWT secret using PowerShell:

    $bytes = New-Object byte[] 32
    $rng = [System.Security.Cryptography.RandomNumberGenerator]::Create()
    $rng.GetBytes($bytes)
    [Convert]::ToBase64String($bytes)
    $rng.Dispose()

Replace JWT_SECRET in .env with the generated value.
Set the database and MySQL root passwords in .env.

Build the backend and start the application:

    docker compose pull db frontend
    docker build -t ghcr.io/auriozen/simple-book-service:latest ./backend
    docker compose up -d --pull never

## Application URLs

- Frontend: http://localhost:5173
- Backend: http://localhost:8080
- Book catalog: http://localhost:8080/books

## API Endpoints

| Method | Endpoint | Authentication |
| --- | --- | --- |
| GET | /books | Public |
| POST | /auth/login | Public |
| POST | /books | Admin JWT |
| PUT | /books/{id} | Admin JWT |
| DELETE | /books/{id} | Admin JWT |

## Administrator Login

Username: admin

The testing password is provided separately through Canvas.

Authenticated requests must include the following header:

    Authorization: Bearer YOUR_JWT_TOKEN

## Security Testing

The following backend tests were completed successfully:

- Anonymous GET requests
- Unauthorized POST requests
- Unauthorized PUT requests
- Unauthorized DELETE requests
- Administrator login
- JWT generation
- Authenticated POST requests
- Authenticated PUT requests
- Authenticated DELETE requests
- Incorrect password rejection
- Invalid JWT rejection

## Security Notes

The .env file is excluded from version control.
Passwords are stored as BCrypt hashes.
JWT signing secrets are supplied through environment variables.
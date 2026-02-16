# Spring Boot Banking API

A banking API built with Spring Boot, JPA, and H2 database.

## Features

- User authentication with JWT
- Account management
- Transaction processing (deposit, withdrawal)
- Transaction history

## Build and Run

```bash
mvn clean install
mvn spring-boot:run
```

## API Endpoints

- POST /api/auth/register - Register user
- POST /api/auth/login - Login user
- GET /api/accounts - Get user accounts
- POST /api/accounts - Create account
- POST /api/transactions/deposit - Deposit money
- POST /api/transactions/withdraw - Withdraw money

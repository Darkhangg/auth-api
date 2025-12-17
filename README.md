# Auth API (Spring Boot)

Simple authentication REST API built with Spring Boot.

## 🚀 Features
- User registration
- User login
- Password hashing with BCrypt
- DTO-based request/response
- RESTful JSON API

## 🛠 Tech Stack
- Java 17
- Spring Boot
- Spring Web
- Spring Data JPA
- Spring Security (basic)
- PostgreSQL (or H2)
- Maven

## 📦 API Endpoints

### Register
POST /api/auth/register

```json
{
  "email": "test@mail.com",
  "password": "123456"
}
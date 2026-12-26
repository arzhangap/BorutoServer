# BorutoServer

A RESTful backend API built with **Kotlin and Ktor**, providing paginated character data, search functionality, and structured JSON responses.

BorutoServer serves character information from the *Boruto: Naruto Next Generations* universe. It demonstrates core backend development concepts, including routing, repository abstraction, dependency injection, request handling, and automated API testing.

## Features

- **Character Retrieval:** Fetch character collections through REST endpoints.
- **Pagination:** Navigate through character data using page-based queries.
- **Search:** Find characters by name using case-insensitive matching.
- **JSON Responses:** Consistent response models using Kotlin Serialization.
- **Dependency Injection:** Manage repository dependencies with Koin.
- **Static Resources:** Serve character images through Ktor.
- **Error Handling:** Handle invalid parameters and unavailable resources.
- **Automated Testing:** Verify API behavior using Ktor's testing framework.

## Tech Stack

| Technology | Purpose |
|---|---|
| Kotlin | Programming language |
| Ktor | Backend framework |
| Koin | Dependency injection |
| Kotlin Serialization | JSON serialization |
| Gradle | Build automation |
| JUnit | Testing |

## Architecture

The project follows a modular structure that separates application configuration, routing, data models, and repository logic.

```text
src/
├── main/
│   ├── kotlin/example/com/
│   │   ├── di/
│   │   │   └── KoinModule.kt
│   │   ├── model/
│   │   │   ├── ApiResponse.kt
│   │   │   └── Hero.kt
│   │   ├── plugins/
│   │   │   ├── DefaultHeaders.kt
│   │   │   ├── Koin.kt
│   │   │   ├── Monitoring.kt
│   │   │   ├── Routing.kt
│   │   │   ├── Serialization.kt
│   │   │   └── StatusPages.kt
│   │   ├── repository/
│   │   │   ├── HeroRepository.kt
│   │   │   └── HeroRepositoryImpl.kt
│   │   ├── routes/
│   │   │   ├── AllHeroes.kt
│   │   │   ├── Root.kt
│   │   │   └── searchHeroes.kt
│   │   └── Application.kt
│   └── resources/
│       ├── images/
│       ├── application.conf
│       └── logback.xml
└── test/
    └── kotlin/example/com/
        └── ApplicationTest.kt
```

### Architectural Responsibilities

- **Routes:** Define HTTP endpoints and handle incoming requests.
- **Repository:** Abstract character data access and implement retrieval and search operations.
- **Models:** Define structured character data and API response objects.
- **Plugins:** Configure application-wide functionality such as serialization, logging, dependency injection, and error handling.
- **Dependency Injection:** Provide repository implementations through Koin.

## API Reference

The server runs on port `8080` by default.

### Base URL

```text
http://localhost:8080
```

### Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/` | Server welcome message |
| GET | `/boruto/heroes` | Retrieve paginated characters |
| GET | `/boruto/heroes/search` | Search characters by name |

### 1. Get All Heroes

Retrieve characters from a specific page.

```http
GET /boruto/heroes?page=1
```

**Query Parameters**

| Parameter | Type | Default | Description |
|---|---|---|---|
| `page` | Integer | `1` | Page number (1–5) |

**Example Response**

```json
{
  "success": true,
  "message": "ok",
  "prevPage": null,
  "nextPage": 2,
  "heroes":

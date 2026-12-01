# NeverlandEvolved API

**An ASP.NET Core Web API built with Clean Architecture, CQRS and JWT authentication.**

It manages games, users and reviews. It is the second version of [NeverlandEvolved](https://github.com/Jocke-1994/NeverlandEvolved), rebuilt to practise a layered architecture where every request goes through MediatR.

## Tech stack

| Part | Technology |
|:---|:---|
| **Framework** | .NET 10, ASP.NET Core Web API |
| **Data** | Entity Framework Core 10, SQL Server |
| **CQRS** | MediatR: commands and queries |
| **Mapping** | AutoMapper between entities and DTOs |
| **Validation** | FluentValidation, run as a MediatR pipeline behaviour |
| **Auth** | JWT bearer tokens with role-based access control |

## Architecture

```
NeverlandEvolved.API/
├── NeverlandEvolved.API/             presentation: controllers, middleware, Program.cs
├── NeverlandEvolved.Application/     application: commands, queries, DTOs, validators
├── NeverlandEvolved.Domain/          domain: entities and interfaces
└── NeverlandEvolved.Infrastructure/  infrastructure: EF Core, repositories, migrations
```

Each layer only knows about the layers inside it. `API` knows about `Application`, never the other way around.

### How a request flows

```
HTTP request
    ↓
Controller           receives the request, sends a command or query through MediatR
    ↓
ValidationBehavior   runs FluentValidation automatically, returns 400 on errors
    ↓
Handler              runs the logic and calls the repository
    ↓
Repository           talks to the database through EF Core
    ↓
HTTP response        the handler returns a DTO, the controller returns 200, 201 or 204
```

Exceptions are turned into consistent error responses by a global exception-handling middleware.

## Endpoints

### Authentication

| Method | URL | Description | Auth |
|:---|:---|:---|:---|
| POST | `/api/auth/login` | Log in and get a JWT | No |

```json
{ "username": "admin", "password": "your-password" }
```

### Games

| Method | URL | Description | Auth |
|:---|:---|:---|:---|
| GET | `/api/games` | Get all games | No |
| GET | `/api/games/{id}` | Get one game | No |
| POST | `/api/games` | Create a game | No |
| PUT | `/api/games/{id}` | Update a game | Admin |
| DELETE | `/api/games/{id}` | Delete a game | Admin |

```json
{ "title": "The Legend of Zelda", "genre": "Action-Adventure", "price": 499.00 }
```

### Users

| Method | URL | Description | Auth |
|:---|:---|:---|:---|
| GET | `/api/users` | Get all users | No |
| GET | `/api/users/{id}` | Get one user | No |
| POST | `/api/users` | Create a user | No |

```json
{ "username": "johndoe", "email": "john@example.com", "password": "secret123" }
```

### Reviews

| Method | URL | Description | Auth |
|:---|:---|:---|:---|
| POST | `/api/reviews` | Create a review | No |

```json
{ "rating": 5, "comment": "Fantastic game!", "gameId": 1, "userId": 1 }
```

## Authentication

Protected endpoints need an `Authorization` header with a valid token from `POST /api/auth/login`:

```
Authorization: Bearer <your-token>
```

There are two roles. **User** is the default for new users. **Admin** is required to update or delete games.

## Run locally

You need the .NET 10 SDK and SQL Server or LocalDB.

1. Clone the repo and check the connection string in `appsettings.Development.json`.
2. Create the database:
   ```bash
   dotnet ef database update --project NeverlandEvolved.Infrastructure --startup-project NeverlandEvolved.API
   ```
3. Start the API:
   ```bash
   dotnet run --project NeverlandEvolved.API
   ```

Run the commands from the `NeverlandEvolved.API/` folder that contains the solution.

## Next steps

- Hash passwords (for example with BCrypt) before they are stored. Today they are stored as entered.
- Add tests for the handlers and validators.

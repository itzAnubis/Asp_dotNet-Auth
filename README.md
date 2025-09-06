# Task API

This is a **.NET 6/7 Web API** for managing tasks. Users can create, update, mark as done, and delete tasks. Authentication is handled via JWT.

## Features

* JWT-based authentication
* Create, read, update, delete tasks
* Mark tasks as completed/pending
* Supports multiple users

## Technologies

* .NET 6/7 Web API
* Entity Framework Core (EF Core)
* SQL Server (or other supported database)
* JWT Authentication

## Getting Started

### Prerequisites

* [.NET 6/7 SDK](https://dotnet.microsoft.com/download)
* SQL Server (or another supported DB)
* [Visual Studio](https://visualstudio.microsoft.com/) or VS Code

### Setup

1. **Clone the repository**

```bash
git clone https://github.com/your-username/dotnet-task-api.git
cd dotnet-task-api
```

2. **Update your database connection string** in `appsettings.json`:

```json
"ConnectionStrings": {
  "DefaultConnection": "Server=localhost;Database=TaskDb;Trusted_Connection=True;"
}
```

3. **Apply migrations**

```bash
dotnet ef database update
```

4. **Run the application**

```bash
dotnet run
```

The API will run on `https://localhost:7190` (or configured port).

## API Endpoints

### Authentication

* **POST** `/api/signin` – Login and get JWT token
* **POST** `/api/signup` – Create a new user

### Tasks

* **GET** `/api/tasks` – Get all tasks for current user
* **POST** `/api/tasks` – Create a new task
* **PUT** `/api/tasks/{id}` – Update task
* **PUT** `/api/tasks/{id}/done` – Mark task as done
* **DELETE** `/api/tasks/{id}` – Delete a task

> **Note:** All task endpoints require `Authorization: Bearer <JWT>` header.

## Usage with Angular Frontend

* Store the JWT token in `localStorage` on login
* Include the token in all API requests to `/tasks` endpoints
* Example in Angular HttpClient:

```ts
const headers = new HttpHeaders({
  'Authorization': `Bearer ${token}`
});
this.http.get<Task[]>('https://localhost:7190/api/tasks', { headers });
```

## Contributing

1. Fork the repository
2. Create a feature branch
3. Commit your changes
4. Push to your branch
5. Open a pull request

## License

MIT License

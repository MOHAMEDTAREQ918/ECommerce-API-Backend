# 🛒 E-Commerce API Backend

A production-ready RESTful API built with **ASP.NET Core** and **Clean Architecture**, designed to power a full-featured e-commerce platform. The project covers the complete shopping lifecycle — from product browsing and cart management to order processing and payment — with a supporting admin dashboard built in ASP.NET MVC.

---

## 🏗️ Architecture

This project follows **Clean Architecture** principles with a strict separation of concerns across four layers:

```
src/
├── Domain/               # Entities, Interfaces, Domain Logic
├── Application/          # Use Cases, DTOs, Service Interfaces
├── Infrastructure/       # EF Core, Redis, External Services
└── API/                  # Controllers, Middleware, Startup
```

**Design Patterns Applied:**
- Repository Pattern
- Unit of Work
- Specification Pattern
- Singleton & Factory Patterns

---

## ✨ Features

### 🔐 Authentication & Authorization
- JWT Bearer Token authentication with refresh token support
- Google OAuth2 social login
- Role-based access control (Customer / Admin)

### 🛍️ Core Modules
| Module | Description |
|---|---|
| Products | CRUD, filtering, search, sorting, pagination |
| Categories | Hierarchical category management |
| Cart | Session-based cart with item management |
| Orders | Full order lifecycle management |
| Payments | Payment processing integration |
| Delivery | Shipping and delivery tracking |
| Reviews | Product review and rating system |
| Admin | Dashboard via ASP.NET MVC |

### ⚙️ Technical Highlights
- **EF Core** with LINQ and code-first migrations
- **Redis** caching for high-frequency read endpoints
- **Pagination, filtering, sorting, and full-text search**
- **Global exception handling** middleware
- **Structured logging** throughout the application
- **Postman** collection for full API testing coverage
- **SDLC** and **Agile** development practices

---

## 🛠️ Tech Stack

| Category | Technologies |
|---|---|
| Language | C# |
| Framework | ASP.NET Core Web API |
| ORM | Entity Framework Core |
| Database | SQL Server |
| Cache | Redis |
| Auth | JWT, Google OAuth2 |
| Dashboard | ASP.NET MVC |
| Testing | Postman |
| Version Control | Git & GitHub |

---

## 🚀 Getting Started

### Prerequisites
- [.NET 8 SDK](https://dotnet.microsoft.com/download)
- SQL Server
- Redis Server

### Installation

```bash
# Clone the repository
git clone https://github.com/MOHAMEDTAREQ918/<repo-name>.git
cd <repo-name>

# Restore dependencies
dotnet restore

# Update appsettings.json with your connection strings
# Then apply migrations
dotnet ef database update

# Run the API
dotnet run --project src/API
```

### Configuration
Update `appsettings.json`:
```json
{
  "ConnectionStrings": {
    "DefaultConnection": "your-sql-server-connection-string",
    "Redis": "localhost:6379"
  },
  "JWT": {
    "SecretKey": "your-secret-key",
    "Issuer": "your-issuer",
    "Audience": "your-audience"
  },
  "GoogleAuth": {
    "ClientId": "your-google-client-id",
    "ClientSecret": "your-google-client-secret"
  }
}
```

---

## 📁 Project Structure

```
ECommerceAPI/
├── src/
│   ├── Domain/
│   │   ├── Entities/
│   │   └── Interfaces/
│   ├── Application/
│   │   ├── DTOs/
│   │   ├── Services/
│   │   └── Specifications/
│   ├── Infrastructure/
│   │   ├── Data/
│   │   ├── Repositories/
│   │   └── Caching/
│   └── API/
│       ├── Controllers/
│       ├── Middleware/
│       └── Program.cs
└── README.md
```

---

## 📬 API Endpoints Overview

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/auth/register` | Register new user |
| POST | `/api/auth/login` | Login with JWT |
| GET | `/api/products` | Get all products (paginated) |
| POST | `/api/cart` | Add item to cart |
| POST | `/api/orders` | Place an order |
| GET | `/api/admin/dashboard` | Admin dashboard (MVC) |

> Full API documentation available via Postman Collection *(link coming soon)*

---

## 🤝 Contributing

Pull requests are welcome. For major changes, please open an issue first to discuss what you would like to change.

---

## 📄 License

This project is licensed under the MIT License.

---

## 👤 Author

**Mohamed Tareq Azmi**
- GitHub: [@MOHAMEDTAREQ918](https://github.com/MOHAMEDTAREQ918)
- LinkedIn: [Mohamed Tareq](https://www.linkedin.com/in/mohamed-tareq-8821853b3)
- Email: mohamed.tareq.azmi.ali@gmail.com

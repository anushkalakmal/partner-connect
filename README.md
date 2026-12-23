# DehaDa – Sri Lankan Matrimonial Platform

> **Two Hearts. One Beautiful Journey.**

DehaDa is a full-stack, modular-monolith matrimonial platform built with **ASP.NET Core Web API (.NET 10)**, **Entity Framework Core + SQL Server**, **SignalR**, and **React + TypeScript + Vite + Tailwind CSS**.

## Architecture

- `DehaDa/`
  - `DehaDa.Domain` – Entities, enums, and domain rules
  - `DehaDa.Application` – DTOs and service interfaces
  - `DehaDa.Infrastructure` – EF Core `DehaDaDbContext`, Identity, SQL Server config, seeder, private file storage, PayHere service, matching engine, notification & audit services
  - `DehaDa.API` – REST controllers, SignalR `ChatHub`, JWT-in-HttpOnly-cookie auth, CORS, Swagger, exception middleware
  - `DehaDa.Tests` – xUnit automated tests
- `dehada-frontend/` – React + TypeScript + Vite + Tailwind CSS (Deep Burgundy, Rose Gold, Warm Ivory)

## Prerequisites

- .NET 10 SDK
- Node.js 22+ & npm
- Microsoft SQL Server (LocalDB, Express, or full SQL Server)

## Quick Start

### 1. Backend
```powershell
cd DehaDa
dotnet restore
dotnet ef migrations add InitialCreate --project DehaDa.Infrastructure --startup-project DehaDa.API
dotnet ef database update --project DehaDa.Infrastructure --startup-project DehaDa.API
dotnet run --project DehaDa.API
```
Swagger UI is available at `http://localhost:5000/swagger`.

### 2. Frontend
```powershell
cd dehada-frontend
npm install
npm run dev
```
Open `http://localhost:5173`.

## Running Tests
```powershell
cd DehaDa
dotnet test
```

## Documentation
- [DEVELOPMENT_STATUS.md](./DEVELOPMENT_STATUS.md)
- [DATABASE_DESIGN.md](./DATABASE_DESIGN.md)
- [PAYMENT_INTEGRATION.md](./PAYMENT_INTEGRATION.md)
- [API_DOCUMENTATION.md](./API_DOCUMENTATION.md)

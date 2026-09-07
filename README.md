# ORQIST Backend

Backend for **ORQIST**, an AI-powered initiative and task management platform built with **ASP.NET Core**.

## Overview

The backend provides the RESTful API and application logic for managing:

* Initiatives
* Tasks
* Task dependencies
* Users and roles
* Statuses
* Notifications
* AI-assisted features
* Task risk and delay analysis

## Architecture

The project follows **Clean Architecture**:

```text
TaskFlow.API
      ↓
TaskFlow.Application
      ↓
TaskFlow.Domain
      ↑
TaskFlow.Infrastructure
```

### Layers

* **API** — HTTP endpoints, authentication, authorization, and request handling.
* **Application** — Application logic, commands, queries, handlers, validation, and interfaces.
* **Domain** — Core entities and business rules.
* **Infrastructure** — Database access, external services, file storage, authentication services, and other implementations.

## Technologies

* C#
* .NET 9
* ASP.NET Core Web API
* Entity Framework Core
* SQL Server
* MediatR
* FluentValidation
* JWT Authentication
* SignalR
* Ollama
* Qwen 2.5 7B Instruct
* ONNX Runtime
* Random Forest

## AI Integration

The backend provides an AI layer through the `ILLMProvider` abstraction.

```text
Application
     ↓
ILLMProvider
     ↓
Ollama
     ↓
Qwen 2.5 7B Instruct
```

This allows AI functionality to remain independent from a specific model or provider.

Current AI-related functionality includes:

* AI-assisted initiative generation
* AI-assisted task generation
* Risk analysis
* Critical task analysis
* Description improvement

## Machine Learning

The backend also integrates trained machine-learning models for task analysis.

```text
Task Data
   ↓
Feature Builder
   ↓
11 Features
   ↓
ONNX Model
   ↓
Prediction
```

Two Random Forest models are used for:

* Task risk prediction
* Task delay prediction

The models are exported to **ONNX** and executed using **ONNX Runtime** within the backend.

## Real-Time Notifications

**SignalR** is used to provide real-time communication between the backend and connected clients.

```text
Backend Event
     ↓
SignalR
     ↓
Connected Clients
     ↓
Notification
```

## Security

The API uses:

* **JWT Authentication**
* **Role-Based Authorization**
* Protected endpoints
* Request validation
* User access checks

## Project Structure

```text
TaskFlow/
├── TaskFlow.API/
├── TaskFlow.Application/
├── TaskFlow.Domain/
└── TaskFlow.Infrastructure/
```

## Database

The application uses **SQL Server** with **Entity Framework Core** for persistence and data access.

The database manages the relationships between users, initiatives, tasks, dependencies, statuses, and related application data.

## Development

### Prerequisites

* .NET 9 SDK
* SQL Server / SQL Server LocalDB
* Ollama
* Qwen 2.5 7B Instruct

### Run the Project

```bash
dotnet restore
dotnet build
dotnet run --project TaskFlow.API
```

Make sure the required configuration and environment variables are available before running the API.

## Purpose

ORQIST combines conventional project and task management with **AI-assisted generation and analysis**, while keeping AI, business logic, data access, and API concerns separated through a structured backend architecture.

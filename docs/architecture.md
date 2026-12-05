# System Architecture – Boutique POS

## 1. Architecture Overview

The Boutique Point of Sale System follows a layered architecture. Each layer has a specific responsibility, making the application easier to maintain, test, and extend.

The system contains four main layers:

1. **UI Layer:** Handles user interactions and displays information.
2. **Services Layer:** Coordinates operations and applies application rules.
3. **Domain Layer:** Contains business entities, business rules, and core logic.
4. **Storage Layer:** Manages data persistence through repository interfaces and implementations.

## 2. Architecture Diagram

```mermaid
flowchart TD
    UI["UI Layer<br/>User Interface"]
    Services["Services Layer<br/>InventoryService<br/>SalesService<br/>PaymentService<br/>ReportService"]
    Domain["Domain Layer<br/>ClothingItem<br/>ClothingVariant<br/>Sale<br/>Payment"]
    Storage["Storage Layer<br/>Repository Interfaces<br/>In-Memory Repositories"]

    UI --> Services
    Services --> Domain
    Services --> Storage
    Storage --> Domain
```

## 3. Layer Responsibilities

### UI Layer
- Displays application screens.
- Collects user input.
- Displays success and error messages.
- Communicates with the Services Layer.

### Services Layer
- Coordinates business operations.
- Connects the UI with domain objects and repositories.
- Handles operations such as registering products, preparing sales, processing payments, and generating reports.

### Domain Layer
- Represents the main business entities.
- Enforces business rules.
- Manages stock quantities, sales, payments, and calculations.

### Storage Layer
- Provides repository interfaces.
- Implements data storage operations.
- Uses in-memory repositories to store and retrieve application data.

## 4. Dependency Rules

The application follows these rules:

- The UI communicates with the Services Layer.
- Services communicate with the Domain and Storage Layers.
- The Domain Layer does not depend on the UI or Storage Layer.
- Storage implementations follow repository interfaces.
- Business rules are enforced in the Domain and Services Layers.

## 5. Benefits of This Architecture

- Separation of responsibilities.
- Easier testing and maintenance.
- Reusable business logic.
- Flexible storage implementation.
- Better organization of the application.
```mermaid
sequenceDiagram
    actor Manager
    participant System
    participant Sales
    participant Inventory
    participant Report

    Manager->>System: Request report

    System->>Sales: Retrieve completed sales
    Sales-->>System: Return sales data

    System->>Inventory: Retrieve stock information
    Inventory-->>System: Return stock data

    System->>Report: Generate report
    Report-->>System: Return generated report

    System-->>Manager: Display report
```
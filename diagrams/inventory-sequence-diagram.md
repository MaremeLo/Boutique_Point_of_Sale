```mermaid
sequenceDiagram
    actor Manager
    participant System
    participant Inventory

    Manager->>System: Select clothing item
    System-->>Manager: Display item details

    Manager->>System: Enter size, color and quantity
    System->>Inventory: Replenish stock

    Inventory->>Inventory: Update quantity
    Inventory-->>System: Confirm stock update

    System-->>Manager: Display success message
```
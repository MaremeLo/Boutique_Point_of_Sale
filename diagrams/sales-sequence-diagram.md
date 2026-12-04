```mermaid
sequenceDiagram
    actor Cashier
    participant System
    participant Inventory
    participant Payment

    Cashier->>System: Select clothing item and variant
    System->>Inventory: Check available quantity

    Inventory-->>System: Return stock availability

    alt Stock available
        System-->>Cashier: Confirm availability
        Cashier->>System: Confirm sale
        System->>Payment: Process payment

        Payment-->>System: Payment successful
        System->>Inventory: Reduce stock quantity
        Inventory-->>System: Confirm stock update

        System-->>Cashier: Display sale confirmation
    else Stock unavailable
        System-->>Cashier: Display insufficient stock
    end
```
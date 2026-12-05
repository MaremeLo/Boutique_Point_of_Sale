# Sequence Diagrams – Boutique POS

## Member 1 – Aissatou Kane (Inventory)

![Inventory Sequence Diagram](images/inventory-sequence.png)

```mermaid
sequenceDiagram
    participant Manager
    participant UI as Inventory Screen
    participant IS as InventoryService
    participant Repo as ClothingItemRepository

    Manager->>UI: Enter clothing details
    Manager->>UI: Submit registration
    UI->>IS: registerClothingItem(item)

    alt Details are valid
        IS->>Repo: save(item)
        Repo-->>IS: Confirmation
        IS-->>UI: Registration successful
        UI-->>Manager: Display success message
    else Details are invalid
        IS-->>UI: Reject registration
        UI-->>Manager: Display error message
    end
```

## Member 2 – Rama Faye (Sales & Payments)

![Sales Sequence Diagram](images/sales-sequence.png)

```mermaid
sequenceDiagram
    participant Cashier
    participant UI as Sales Screen
    participant SS as SalesService
    participant Sale
    participant Variant as ClothingVariant

    Cashier->>UI: Start a sale
    UI->>SS: prepareSale()
    SS->>Sale: Create new sale
    Sale-->>SS: Sale created

    loop For each selected item
        Cashier->>UI: Select item and quantity
        UI->>SS: Add item to sale
        SS->>Variant: isAvailable(quantity)

        alt Stock is available
            Variant-->>SS: true
            SS->>Sale: addItem(item)
            SS-->>UI: Item added
        else Insufficient stock
            Variant-->>SS: false
            SS-->>UI: Reject item
            UI-->>Cashier: Display insufficient stock
        end
    end

    UI-->>Cashier: Display sale summary
```

## Member 3 – Mareme Lo (Reports)

![Reports Sequence Diagram](images/reports-sequence.png)

```mermaid
sequenceDiagram
    participant Manager
    participant UI as Reports Screen
    participant RS as ReportService
    participant Repo as SaleRepository

    Manager->>UI: Open sales report
    UI->>RS: reviewCompletedSales()
    RS->>Repo: findAll()
    Repo-->>RS: Return all sales

    RS->>RS: Filter completed sales

    opt Manager selects a date range
        Manager->>UI: Select date range
        UI->>RS: Apply date filter
        RS->>RS: Filter sales by date
    end

    RS-->>UI: Return completed sales
    UI-->>Manager: Display sales report
```
```mermaid
classDiagram
    class User {
        +int id
        +String name
        +String username
        +String password
    }

    class Cashier {
        +processSale()
    }

    class Manager {
        +manageProducts()
        +replenishStock()
        +reviewSales()
    }

    class ClothingItem {
        +int id
        +String name
        +String category
        +double price
    }

    class StockVariant {
        +String size
        +String color
        +int quantity
        +int reorderLevel
        +updateQuantity()
    }

    class Sale {
        +int id
        +Date date
        +double total
        +String status
        +calculateTotal()
    }

    class SaleItem {
        +int quantity
        +double unitPrice
        +calculateSubtotal()
    }

    class Payment {
        +int id
        +double amount
        +String method
        +String status
        +processPayment()
    }

    class Report {
        +generateSalesReport()
        +generateLowStockReport()
    }

    User <|-- Cashier
    User <|-- Manager

    ClothingItem "1" --> "*" StockVariant : has
    Sale "1" --> "*" SaleItem : contains
    SaleItem "*" --> "1" ClothingItem : refers to
    Sale "1" --> "1" Payment : paid through

    Cashier "1" --> "*" Sale : processes
    Manager --> Report : generates
    ```
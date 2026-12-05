```mermaid
classDiagram

class ClothingItem {
    -int id
    -String name
    -String category
    +updateDetails()
}

class ClothingVariant {
    -int id
    -String size
    -String color
    -int quantity
    -number price
    +increaseStock()
    +decreaseStock()
    +isAvailable()
}

class Sale {
    -int id
    -Date date
    -number totalAmount
    -String status
    +addItem()
    +calculateTotal()
    +completeSale()
}

class SaleItem {
    -int quantity
    -number unitPrice
    +calculateSubtotal()
}

class Payment {
    <<abstract>>
    -int id
    -number amount
    -Date date
    +process()
}

class CashPayment {
    -number cashReceived
    +process()
    +calculateChange()
}

class CardPayment {
    -String cardReference
    +process()
}

ClothingItem "1" *-- "1..*" ClothingVariant
Sale "1" *-- "1..*" SaleItem
SaleItem "*" --> "1" ClothingVariant

Payment <|-- CashPayment
Payment <|-- CardPayment

class InventoryService {
    +registerClothingItem()
    +replenishStock()
}

class SalesService {
    +prepareSale()
    +completeSale()
}

class PaymentService {
    +processPayment()
}

class ReportService {
    +reviewCompletedSales()
    +checkLowStockItems()
}

InventoryService ..> ClothingItem
SalesService ..> Sale
SalesService ..> ClothingVariant
PaymentService ..> Payment
ReportService ..> Sale
ReportService ..> ClothingVariant

class Repository~T~ {
    <<interface>>
    +findById(id: number): T
    +findAll(): T[]
    +save(item: T): void
    +delete(id: number): void
}

class ClothingItemRepository {
    <<interface>>
}

class SaleRepository {
    <<interface>>
}

class InMemoryRepository~T~ {
    -Map~number, T~ items
    +findById(id: number): T
    +findAll(): T[]
    +save(item: T): void
    +delete(id: number): void
}

Repository~T~ <|.. InMemoryRepository~T~
Repository~T~ <|-- ClothingItemRepository
Repository~T~ <|-- SaleRepository

InventoryService ..> ClothingItemRepository : uses
SalesService ..> SaleRepository : uses
ReportService ..> SaleRepository : reads
ReportService ..> ClothingItemRepository : reads

class Payable {
    <<interface>>
    +process()
}

Payable <|.. CashPayment
Payable <|.. CardPayment
```
# Use Case Diagrams – Boutique POS

## Member 1 – Aissatou Kane (Inventory)

![Inventory Use Case](images/inventory-use-case.png)

```mermaid
usecase-beta
direction LR

actor Manager

systemBoundary Inventory["Boutique POS - Inventory"]
    Register("Register Clothing Item")
    Replenish("Replenish Stock")
end

Manager --> Register
Manager --> Replenish
```

## Member 2 – Rama Faye (Sales & Payments)

![Sales Use Case](images/sales-use-case.png)

```mermaid
usecase-beta
direction LR

actor Cashier

systemBoundary Sales["Boutique POS - Sales and Payments"]
    Prepare("Prepare a Sale")
    Payment("Collect Payment")
end

Cashier --> Prepare
Cashier --> Payment
```

## Member 3 – Mareme Lo (Reports)

![Reports Use Case](images/reports-use-case.png)

```mermaid
usecase-beta
direction LR

actor Manager

systemBoundary Reports["Boutique POS - Reports"]
    Review("Review Completed Sales")
    LowStock("Check Low-Stock Items")
end

Manager --> Review
Manager --> LowStock
```
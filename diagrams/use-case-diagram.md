```mermaid
flowchart LR
    Cashier([Cashier])
    Manager([Manager])

    subgraph POS["Boutique Point of Sale System"]
        UC1([Process a Sale])
        UC2([Collect Payment])
        UC3([Check Product Availability])
        UC4([Manage Clothing Items])
        UC5([Replenish Stock])
        UC6([Review Sales])
        UC7([Check Low Stock])
    end

    Cashier --> UC1
    Cashier --> UC2
    Cashier --> UC3

    Manager --> UC4
    Manager --> UC5
    Manager --> UC6
    Manager --> UC7
```
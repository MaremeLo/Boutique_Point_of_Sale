# OOP Principles – Boutique POS

## 1. Encapsulation

Encapsulation protects an object's internal data by keeping attributes private and providing public methods to access or modify them.

**Example:** `ClothingVariant` keeps its quantity private and provides `increaseStock()` and `decreaseStock()` to manage stock.

## 2. Inheritance

Inheritance allows a class to reuse and extend the properties and methods of another class.

**Example:** `CashPayment` and `CardPayment` inherit from the abstract class `Payment`.

## 3. Polymorphism

Polymorphism allows different classes to implement the same method in different ways.

**Example:** Both `CashPayment` and `CardPayment` implement `process()`, but each handles payment differently.

## 4. Abstraction

Abstraction hides implementation details and exposes essential operations.

**Examples:**
- `Payment` is an abstract class.
- `Payable` is an interface implemented by `CashPayment` and `CardPayment`.

## 5. Relationships Between Classes

The system uses different relationships:

- **Composition:** A `ClothingItem` contains `ClothingVariant` objects.
- **Composition:** A `Sale` contains `SaleItem` objects.
- **Association:** A `SaleItem` refers to a `ClothingVariant`.
- **Inheritance:** Payment types inherit from `Payment`.

## 6. Generics

Generics allow reusable classes and methods to work with different data types.

**Example:** `Repository<T>` and `InMemoryRepository<T>` can manage different types of objects, such as `ClothingItem` and `Sale`.

## 7. Map Collection

The system uses a `Map<number, T>` in `InMemoryRepository` to store objects using their IDs as keys.

This makes it easier to find, save, and delete records.

## 8. Conclusion

The Boutique POS System applies the main OOP principles to create a modular, reusable, and maintainable application. These principles help organize the code and represent real-world business operations.
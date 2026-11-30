
# 🛒 Shopping System – Java

<p align="center">
  A Java shopping application demonstrating object-oriented design, shopping cart management, and bill generation.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Java-21-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white" alt="Java 21"/>
  <img src="https://img.shields.io/badge/OOP-Object--Oriented_Programming-3776AB?style=for-the-badge" alt="OOP"/>
  <img src="https://img.shields.io/badge/Interface-Console-1F4E78?style=for-the-badge" alt="Console"/>
</p>

---

## 📌 About the Project

The **Shopping System** is a Java project developed to practise Object-Oriented Programming (OOP), object relationships, and collection management through a simple retail shopping workflow.

The application models customers, products, shopping carts, and bills using dedicated Java classes. Products can be added to or removed from a shopping cart, associated with quantities, and used to calculate the total purchase amount.

The current implementation demonstrates a predefined shopping transaction through the console, using in-memory data storage.

---

## ✨ Key Features

- 👤 **Customer Management** — Associate customers with multiple shopping carts and bills.
- 📦 **Product Modelling** — Represent products with individual names and prices.
- 🛒 **Shopping Cart** — Add products with quantities and remove existing cart entries.
- 🔢 **Quantity Management** — Store quantities associated with individual cart entries.
- 💰 **Total Calculation** — Calculate the overall cost using product prices and quantities.
- 🧾 **Bill Generation** — Display product names, quantities, unit prices, subtotals, and the final amount.
- 💻 **Console Demonstration** — Execute a predefined shopping scenario and display its results.

---

## 🧠 OOP Concepts Applied

| Concept | Description |
|---|---|
| **Classes and Objects** | Model products, customers, shopping carts, and bills as Java objects. |
| **Encapsulation** | Declare fields as private and provide access through public methods. |
| **Constructors** | Initialise objects and their associated collections. |
| **Association** | Connect customers with their carts and bills. |
| **Aggregation** | Store references to existing items inside shopping carts. |
| **Collections** | Use `ArrayList` to manage items, quantities, carts, and bills. |
| **Object Interaction** | Delegate total calculation from `Bill` to `Cart`. |

---

## 🛠️ Technologies & Tools

<p align="center">
  <img src="https://img.shields.io/badge/IntelliJ_IDEA-IDE-000000?style=for-the-badge&logo=intellijidea&logoColor=white" alt="IntelliJ IDEA"/>
  <img src="https://img.shields.io/badge/Java-Collections_Framework-3776AB?style=for-the-badge" alt="Java Collections Framework"/>
  <img src="https://img.shields.io/badge/Git-Version_Control-F05032?style=for-the-badge&logo=git&logoColor=white" alt="Git"/>
  <img src="https://img.shields.io/badge/GitHub-Repository-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"/>
</p>

The project is configured for Java 21 and uses the standard Java library without external dependencies or a database.

---

## 📂 Project Structure

```text
ShoppingSystem/
├── .idea/
├── src/
│   ├── Main.java
│   ├── Item.java
│   ├── Cart.java
│   ├── Bill.java
│   └── Customer.java
├── .gitignore
├── ShoppingSystem.iml
└── README.md
```

### Class Responsibilities

| Class | Responsibility |
|---|---|
| [`Main`](src/Main.java) | Entry point that demonstrates a complete shopping transaction. |
| [`Item`](src/Item.java) | Represents a product with a name and price. |
| [`Cart`](src/Cart.java) | Manages items, quantities, and total cost calculation. |
| [`Bill`](src/Bill.java) | Generates and displays billing details from a shopping cart. |
| [`Customer`](src/Customer.java) | Maintains customer information and associated carts and bills. |

---

## 🔗 System Architecture

```mermaid
classDiagram
    Customer --> "0..*" Cart : holds
    Customer --> "0..*" Bill : holds
    Bill --> Cart : references
    Cart --> "0..*" Item : contains

    class Item {
        -String name
        -double price
        +getName() String
        +getPrice() double
    }

    class Cart {
        -ArrayList~Item~ items
        -ArrayList~Integer~ quantities
        +addItem(Item item, int quantity)
        +removeItem(Item item)
        +getTotal() double
    }

    class Bill {
        -Cart cart
        +getTotalAmount() double
        +printBill()
    }

    class Customer {
        -String name
        -ArrayList~Cart~ carts
        -ArrayList~Bill~ bills
        +addCart(Cart cart)
        +addBill(Bill bill)
    }
```

### Application Workflow

```mermaid
flowchart TD
    A[Create Customer and Products] --> B[Create Shopping Cart]
    B --> C[Add Items with Quantities]
    C --> D[Generate Bill]
    D --> E[Calculate Cart Total]
    E --> F[Display Billing Details]
```

The cart uses parallel collections to associate each item with its quantity. The total is calculated by multiplying each item's unit price by its quantity and summing the resulting values.

The `Bill` class delegates the total calculation to the `Cart` class.

---

## ▶️ How to Run

### Prerequisites

- Java Development Kit (JDK 21)
- IntelliJ IDEA or another Java-compatible IDE
- Git (optional)

### 1. Clone the Repository

```bash
git clone https://github.com/SymbianDevAhmed/ShoppingSystem.git
cd ShoppingSystem
```

### 2. Run the Application

**Using IntelliJ IDEA**

1. Open the project directory.
2. Configure the Project SDK to JDK 21.
3. Open [`src/Main.java`](src/Main.java).
4. Run the `main()` method.
5. Review the generated bill in the console.

**Using the Command Line**

From the project root:

```bash
javac -d out src/*.java
java -cp out Main
```

The demonstration runs automatically without requiring user input.

---

## 📊 Example Output

The predefined transaction creates a customer named Ahmed and adds two laptops and three mice to a shopping cart.

```text
Customer: Ahmed
Bill
--------------------
Laptop | Quantity: 2 | Price: 1000.0 | Total: 2000.0
Mouse | Quantity: 3 | Price: 50.0 | Total: 150.0
--------------------
Total Amount: 2150.0
```

### Transaction Summary

| Product | Unit Price | Quantity | Subtotal |
|---|---:|---:|---:|
| Laptop | 1000.00 | 2 | 2000.00 |
| Mouse | 50.00 | 3 | 150.00 |
| **Total** | | | **2150.00** |

---

## 📋 Project Scope

This project focuses on Java fundamentals and object-oriented modelling rather than a production-ready retail application.

The current implementation uses predefined data and in-memory collections. It does not include an interactive menu, database persistence, payment processing, input validation, or automated tests.

---

## 🎯 Learning Objectives

- Apply Java fundamentals and Object-Oriented Programming to a retail workflow.
- Design classes with clearly defined responsibilities.
- Model relationships between customers, carts, products, and bills.
- Manage dynamic collections using `ArrayList`.
- Implement quantity-based pricing and total calculations.
- Coordinate behaviour through method calls between objects.

---

## 👨‍💻 Author

**[Ahmed Gaber](https://github.com/SymbianDevAhmed)**

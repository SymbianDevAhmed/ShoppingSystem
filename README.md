# 🛒 Shopping System – Java

<p align="center">
  A Java console demo that builds a shopping cart and generates an itemised customer bill.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white" alt="Java"/>
  <img src="https://img.shields.io/badge/IntelliJ IDEA-C71A36?style=for-the-badge" alt="IntelliJ IDEA"/>
  <img src="https://img.shields.io/badge/OOP-Object--Oriented_Programming-3776AB?style=for-the-badge" alt="OOP Object--Oriented_Programming"/>
</p>

---

## 📌 About the Project

The project demonstrates fundamental **Object-Oriented Programming (OOP)** concepts in Java by modeling a simple store system using four main classes:

- `Item`
- `Cart`
- `Bill`
- `Customer`

The system allows a customer to own carts and bills, add items with quantities to a cart, calculate the total cost, and generate a detailed bill.

---

## ✨ Key Features

- 📋 Associate carts and bills with a customer.
- ⚙️ Track item quantities and unit prices.
- 📊 Calculate line totals and the amount due.

---

## 🚀 First demo

Open [`Main.java`](src/Main.java) to follow the demo. An `Item` supplies a unit price, `Cart` pairs each item with a quantity, and `Bill` shows line totals and the amount due. `Customer` keeps the associated carts and bills. To explore the calculation, change a quantity in the demo and run it again.

```text
Customer: Ahmed

Bill
--------------------
Laptop | Quantity: 2 | Price: 1000.0 | Total: 2000.0
Mouse | Quantity: 3 | Price: 50.0 | Total: 150.0
--------------------
Total Amount: 2150.0
```

---

## 🧠 OOP Concepts Applied

- Classes and Objects
- Encapsulation
- Constructors
- Getters and Setters
- Composition
- Object Relationships
- `ArrayList` Collections
- Methods and Object Interaction

---

## 🛠️ Technologies & Tools

<p align="center">
  <img src="https://img.shields.io/badge/IntelliJ IDEA-1B6AC6?style=for-the-badge" alt="IntelliJ IDEA"/>
  <img src="https://img.shields.io/badge/GitHub-Repository-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub Repository"/>
</p>

The project can be run directly from IntelliJ IDEA.

---

## 📂 Project Structure

```text
ShoppingSystem/
├── src/
│   ├── Main.java
│   ├── Item.java
│   ├── Cart.java
│   ├── Bill.java
│   └── Customer.java
├── ShoppingSystem.iml
└── README.md
```

---

## ▶️ How to Run

### Prerequisites

- A JDK configured in IntelliJ IDEA

### Run in IntelliJ IDEA

1. Clone or download the repository and open its root folder in IntelliJ IDEA.
2. Mark `src` as a Sources Root if needed.
3. Run [`Main.java`](src/Main.java) and review the output in the console.

---

## 🎯 Learning Objectives

- Model how customers, carts, items, and bills interact using Java objects and collections.

---

## 👨‍💻 Developer

**[Ahmed Gaber](https://github.com/SymbianDevAhmed)**

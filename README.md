# 🖥️ Employee & Product Management System
**Java | OOP | NetBeans | University Project**

A console-based desktop application for managing employees and products, built with Java using object-oriented programming principles. Developed in NetBeans IDE.

---

## ✨ Features

- **Add** new employees and products
- **Print** all records (with sorting options)
- **Search** by name or other criteria
- **Delete** records with search-first confirmation
- **Edit** existing records
- Input validation (email format, required fields)
- Menu-driven console interface

---

## 🏗️ Project Structure

```
src/azooz/
├── Azooz.java       # Main entry point — login & role selection
├── client.java      # Client role menu & operations
├── Employee.java    # Employee class + product management menu
├── product.java     # Product model (name, price, quantity...)
├── add.java         # Add employee / product logic
├── Print.java       # Print all with sort options
├── search.java      # Search logic (base class)
├── Edit.java        # Edit records
└── Delete.java      # Delete records
```

---

## 🏛️ OOP Concepts Used

| Concept | Where |
|---------|-------|
| Inheritance | `Employee` and `client` extend `search` |
| Encapsulation | Private fields with getters/setters + input validation |
| Polymorphism | Shared menu operations across roles |
| ArrayList | Dynamic storage for employees and products |

---

## ▶️ How to Run

### Option 1: NetBeans IDE
1. Open NetBeans
2. File → Open Project → select the `azooz/` folder
3. Press **Run (F6)**

### Option 2: Command Line
```bash
# Compile
javac -d bin src/azooz/*.java

# Run
java -cp bin azooz.Azooz
```

### Option 3: Run the JAR directly
```bash
java -jar dist/azooz.jar
```

---

## 🛠️ Tech Stack
- Java (JDK 8+)
- NetBeans IDE
- Standard Java libraries (ArrayList, Scanner)

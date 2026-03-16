# Architecture (ITR1)
![Architecture sketch](https://github.com/hvpham-yorku/project-group-14-budget-expenses-tracker/blob/main/docs/ArchitectureDiagrameecs2311.drawio.png)
## Overview

For Iteration 1, our goal was to build the core parts of the Student Budget & Expenses Tracker.
We focused on:

- the main business logic,
- a fake (in-memory) database,
- unit tests, and
- a simple GUI page.

We intentionally kept the design simple so it is easy to test and extend in later iterations.

---

## How the system is structured

Our system is divided into a few clear layers.

---
## Running the Application

### 1. Start the Backend

Navigate to the backend folder:

cd backend

Run with in-memory / stub database :

./mvnw spring-boot:run -Dspring-boot.run.profiles=h2


The backend runs on:

http://localhost:8080

---

### 2. Start the Frontend

Open another terminal and run:

cd frontend  
npm install  
npm start  

The frontend runs on:

http://localhost:3000


---

### 2. Controllers

Controllers are responsible for handling web requests.

Package:
com.yorku.budgettracker.budgettracker.controller

They act as the entry point between the user interface (or API requests) and the rest of the system.

---

### 3. Service layer (business logic)

All important calculations and rules are placed in the service layer.

Main class:
BudgetService

This class is responsible for:

- calculating total expenses for a term,
- calculating the remaining balance,
- checking whether a user is over budget.

Keeping the logic in the service layer makes the system easier to test and maintain.

---

### 4. Stub data store (fake database)

For Iteration 1, we do not use a real database.

Instead, we use a simple in-memory data store.

Package:
com.yorku.budgettracker.budgettracker.stub

Main components:
- ExpenseStore (interface)
- InMemoryExpenseStore (ArrayList-based implementation)

This fake database stores data only in memory and also contains some initial sample data.

---

### 5. Domain models

The domain classes represent the main objects in the system.

Package:
com.yorku.budgettracker.budgettracker.model

Examples include:
- Expense
- Term

These classes only store data and do not contain business logic.

---

## Overall flow of the system

The interaction between the components works like this:

GUI or Controller  
- BudgetService  
- InMemoryExpenseStore (stub data store)  
- Domain models (Expense, Term)

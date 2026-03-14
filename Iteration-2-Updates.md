# Iteration 2 Updates

## Overview

In this iteration, we made a lot of changes to both the backend and frontend. The main improvement was moving from only using the in-memory stub store to also supporting a real persistent database with PostgreSQL. We also added more testing, improved the UI, and introduced new features like charts, profile settings, currency conversion, and a York University cost estimator.

---

## Major Changes in Source Code Structure

One of the biggest changes in this iteration was the database structure.

In Iteration 1, the system mainly used the in-memory stub store:
- `ExpenseStore`
- `InMemoryExpenseStore`

In Iteration 2, we added a proper data access layer so the service no longer depends directly on only one type of storage.

New data access classes added:
- `ExpenseDataAccess`
- `DbExpenseDataAccess`
- `StubExpenseDataAccess`

This means the service layer now depends on the `ExpenseDataAccess` interface instead of talking directly to the data store.

We also added:
- `DataLoader` for inserting default sample data
- integration test classes under a separate integration test folder
- updated service tests for the new data access structure

The project structure is now more organized because the backend has clearer separation between:
- controllers
- service layer
- repository layer
- data access layer
- stub layer
- tests

---

## Major Behaviour Changes in the System

The system behaviour changed a lot in this iteration.

### 1. Persistent database support
The application now supports a real PostgreSQL database, so budget and expense data can be stored permanently instead of disappearing when the application restarts.

### 2. Stub and real database switching
The system can now switch between:
- in-memory/stub database
- H2 database
- PostgreSQL database

This is done using Spring profiles, so we can test the system in different modes without changing the actual service logic.

### 3. Seed/default data
Default sample data is automatically loaded when the database is empty. This makes it easier to test the application right away.

### 4. Better dashboard
The dashboard was improved to show:
- total budget
- total spent
- remaining balance
- financial health score
- smart spending advice
- recent transactions

### 5. Charts page
We added a charts page so users can see their spending visually. This helps users understand where their money is going instead of only reading numbers.

### 6. Profile improvements
We added a profile page where users can:
- enter student information
- choose a home currency
- view their values in another currency

This is especially useful for international students.
### 7. York University Cost Estimator

One of the major features added in this iteration is a York University Cost Estimator.

During the first deliverable presentation, the professor pointed out that many budgeting or expense tracking apps already exist and asked what makes our system unique. Based on that feedback, we decided to add a feature that would make the tracker more useful specifically for York University students.

The York Cost Estimator allows students to estimate the cost of attending York by selecting information such as:

- faculty
- program
- student type (domestic or international)
- residence
- room type
- dining plan

Using this information, the system calculates estimated costs including:

- tuition (per credit and total)
- residence fees
- dining plan costs
- estimated books and supplies
- additional residence fees

This gives York students a clearer idea of what their total expenses might look like for the academic year. Instead of manually calculating these costs, students can see an estimate directly inside the budgeting application, which helps them plan their finances more effectively.

---

## Testing Added in This Iteration

We added both unit tests and integration tests.

### Unit tests
Unit tests were added for the service layer, especially `BudgetService`.

These tests check things like:
- adding expenses
- calculating total expenses
- calculating remaining balance
- checking if the budget is exceeded
- filtering expenses by term

The unit tests use the stub data access implementation instead of the real database.

### Integration tests
Integration tests were added for the persistence layer.

These include:
- `BudgetRepositoryIntegrationTest`
- `ExpenseRepositoryIntegrationTest`

These tests make sure the database layer works properly when saving and retrieving data.

We also separated the test files into different folders for:
- unit tests
- integration tests

---

## Architecture Changes

Yes, the architecture changed in this iteration.

In Iteration 1, the flow was mostly:

GUI -> Controller -> Service -> Stub Store -> Domain Models

In Iteration 2, it became:

Frontend -> Controller -> Service -> ExpenseDataAccess -> StubExpenseDataAccess or DbExpenseDataAccess -> Database / In-Memory Store

This change was important because it made the system more flexible and better structured. The service layer now depends on an interface, which makes switching data sources easier and also improves testing.

---

## Known Issues / Things Not Fully Finished

There are still a few things that could be improved more in future iterations:

- The York tuition data currently includes only a limited number of faculties and programs.
- The residence estimator does not yet include every York residence type.
- Some York data is entered manually into local data files instead of being automatically scraped from the York website.
- The cost estimator can still be expanded with more complete tuition and residence options.
- More integration tests could still be added for additional repository methods.

---

## Updated Architecture Diagram

The architecture diagram was updated to reflect the new data access layer and database support.

The updated version should now show:

Frontend / GUI  
→ Controllers  
→ Service Layer  
→ ExpenseDataAccess Interface  
→ StubExpenseDataAccess or DbExpenseDataAccess  
→ In-Memory Store / PostgreSQL / H2  
→ Domain Models

This is different from Iteration 1 because the service no longer talks directly to only the stub store.

---
### Added User Stories
![IMG_1702](https://github.com/user-attachments/assets/6726c081-6678-40ff-99b6-7f91c2f0ac51)s

![IMG_1703](https://github.com/user-attachments/assets/4b98f079-8bfb-4c71-99c5-a44645e0e21d)

---

## Summary

Overall, Iteration 2 made the project much stronger technically and functionally. The system now supports a real database, has more testing, improved frontend pages, better budgeting features, and a York-specific cost estimator that makes the application more unique compared to a regular expense tracker.
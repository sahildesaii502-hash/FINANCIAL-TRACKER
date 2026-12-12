
# FinTrack – Personal Budget & Expense Tracker

FinTrack is a Python-based personal finance management application designed to help users track income, monitor expenses, manage monthly budgets, and analyse spending patterns.

The application uses object-oriented programming, data structures, algorithms, file handling, recursion, and a menu-driven interface to provide an organised approach to personal financial management.

## Project Overview

FinTrack is a console-based Python application that allows users to:

- Load transaction history from a text file.
- Calculate total spending across different categories.
- Compare expenses against monthly budget limits.
- Generate a category-wise monthly spending matrix.
- Identify purchases matched with refunds.
- Search transactions using specific dates.
- Export financial reports.
- Save and restore transaction records and budget limits.

## Project Structure

| File | Description |
|---|---|
| `fintrack.py` | Contains Transaction and BudgetTracker classes and core application logic. |
| `main.py` | Main console application with a menu-driven interface (12 options). |
| `transactions.txt` | Sample transaction dataset containing 37 transactions from January–April 2026. |
| `requirements.txt` | Dependency information (not required for the console application). |
| `JOURNAL.md` | Developer journal documenting project development. |
| `DEMO.md` | Demonstration screenshots and descriptions. |

## Technologies Used

- **Programming Language:** Python 3.9+
- **Development Environment:** Visual Studio Code
- **Version Control:** Git and GitHub
- **Data Storage:** Plain-text files
- **Programming Concepts:** Object-Oriented Programming, Data Structures, Algorithms, Recursion and File Handling.

## Installation and Execution

### Step 1: Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### Step 2: Open the Project Folder

```bash
cd FinTrack
```

### Step 3: Run the Application

```bash
python main.py
```

If Python is not recognised, try:

```bash
python3 main.py
```

**Note:** No external Python packages are required. The application uses Python's standard library.

## Application Features

| Option | Feature | Description |
|---|---|---|
| 1 | Load Transactions | Reads transactions from a text file. |
| 2 | View Transactions | Displays all transactions and net totals. |
| 3 | Add Transaction | Adds new income or expense records. |
| 4 | Category Summary | Calculates category-wise spending and budget utilisation. |
| 5 | Monthly Spending Matrix | Displays category-wise spending across 12 months. |
| 6 | Set Budget | Creates or updates monthly category budget limits. |
| 7 | Refund Matching | Identifies purchases and corresponding refunds. |
| 8 | Date Search | Searches transactions using recursive binary search. |
| 9 | Export Report | Generates a financial report in a text file. |
| 10 | Save Session | Saves transactions and budget limits. |
| 11 | Load Session | Restores previously saved financial records. |
| 12 | Quit | Exits the application. |

## Transaction Data Format

The application reads transactions from `transactions.txt`.

Each transaction follows this format:

```text
MM/DD/YYYY,description,category,amount
```

Example:

```text
01/05/2026,Grocery Mart,Groceries,-86.47
01/03/2026,Paycheck,Income,2100.00
```

**Transaction Rules:**
- Negative amounts represent expenses.
- Positive amounts represent income or refunds.
- Income is identified through the category `Income`.
- Invalid records are skipped and reported during loading.

## Programming Concepts Implemented

| Concept | Implementation |
|---|---|
| Variables and Expressions | Financial calculations and currency formatting. |
| Functions | Transaction processing and budget calculations. |
| Conditional Statements | Input validation and menu navigation. |
| For Loops | Monthly matrix and summary generation. |
| While Loops | Main application menu and input validation. |
| Strings | Transaction parsing and formatting. |
| Lists | Transaction storage and filtering. |
| Two-Pointer Algorithm | Refund and purchase matching. |
| Dictionaries | Category totals and budget limits. |
| Two-Dimensional Lists | Monthly spending matrix. |
| Recursion | Binary search for date-based transactions. |
| File Handling | Reading, saving and exporting financial records. |
| Object-Oriented Programming | Transaction and BudgetTracker classes. |

## Generated Files

During execution, the application can generate:

- `fintrack_report.txt` – Exported financial summary and monthly spending matrix.
- `fintrack_session.txt` – Saved transactions and budget limits.

## Limitations

- Loading the same transaction file repeatedly can create duplicate records.
- Refund matching supports only full refunds within the same category.
- Category names are case-sensitive.
- The application currently supports plain-text storage only.
- There is no undo or delete functionality.
- Data is stored locally and does not support multiple users or encryption.

## Project Objective

The primary objective of FinTrack is to demonstrate how Python programming concepts can be applied to a real-world personal finance problem.

By combining transaction management, budgeting, financial calculations, algorithms and file handling, the project provides a practical introduction to building software-based financial management solutions.

---

**Project:** FinTrack – Personal Budget & Expense Tracker  
**Language:** Python  
**Application Type:** Console-Based Application  
**Version:** 1.0

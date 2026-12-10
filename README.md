Library Management System

A Python-based Library Management System that allows library staff to manage books, members, borrowing transactions, returns, and overdue fines through a Command-Line Interface (CLI).

This project was maintained and enhanced as part of the SW 411 – Software Maintenance and Evolution course project.

Features

1. Book Management

* Add and remove books.
* Search for books by title, author, and genre.
* Search using complete or partial ISBN.
* Track book availability.

2. Member Management

* Register library members.
* Support Basic and Premium membership types.
* Manage member borrowing limits.

3. Borrowing and Returning

* Process book borrowing and returning.
* Record borrowing transactions.
* Calculate overdue fines.

4. Overdue Tracking

* Identify overdue transactions.
* Calculate fines based on overdue days.
* Track returned and active transactions.

5. Library Reports

* Generate library reports.
* Display registered members and book information.
* Show the library address in Riyadh, Saudi Arabia.
* Display fines in Saudi Riyals (SAR).

6. Data Persistence

* Store and retrieve library information using JSON files.
* Preserve system data between sessions.
* Handle damaged JSON files safely with a clear error message without modifying the damaged file.

Maintenance Improvements

The system was enhanced through four maintenance change requests:

Type	Improvement
Corrective	Added safe error handling for damaged library_data.json files.
Adaptive	Updated the library address to King Fahd Road, Riyadh, and changed the fine currency to SAR.
Perfective	Enhanced book search to support complete and partial ISBN searches.
Preventive	Added automated regression tests to protect loan-period, overdue-status, and fine-calculation rules.

Technologies Used

* Python 3
* Object-Oriented Programming (OOP)
* JSON
* unittest
* Git and GitHub

Getting Started

Prerequisites

* Python 3.x
* Git

No external Python packages are required.

Installation

Clone the repository:

git clone https://github.com/Raghad919/library-management-system-python.git

Navigate to the project directory:

cd library-management-system-python

Run the Application

python main.py

The application will display a command-line menu that allows library staff to perform the available library operations.

Running Tests

Run the complete test suite using:

python -m unittest test_library.py -v

Test Coverage

The automated tests cover the main library operations and maintenance improvements.

The preventive regression tests specifically verify:

* Loan period is 14 days.
* A transaction is not overdue on its due date.
* A transaction becomes overdue the following day.
* Returned transactions are no longer considered overdue.
* Fine calculation is correct:
    * 0 for the due date.
    * 10 for one day late.
    * 50 for five days late.

Test Results: 13 tests executed successfully. All tests passed.

Data Storage

The system uses library_data.json to store library information, including book records, member records, and transaction data.

If the data file contains invalid JSON, the system displays an error message and stops safely without overwriting the damaged file.

Project Information

* Course: SW 411 – Software Maintenance and Evolution
* Semester: First Semester 1448H (2026)
* Project: Give an Old Project a Second Life
* Programming Language: Python
* Interface: Command-Line Interface (CLI)

Team Members

* Raghad Alsemaih
* Rania Abdullah Farhan
* Shatha Alghamdi
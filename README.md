# Student Management System

**Author:** [Your Name]
**Course / Module:** [Course Name]
**Language:** Python 3 (run in Google Colab)

---

## 1. Overview

This project is a command-line student record manager. It lets a user register new students, view everyone in a table, search for a specific student, edit their details, and delete records. I built it to practise core Python ideas: classes, lists of dictionaries, loops, input validation and working with the pandas library.

The whole program runs in a single Google Colab cell, so there is nothing to set up locally.

## 2. Table of Contents

1. [Overview](#1-overview)
2. [Features](#3-features)
3. [How to Run It](#4-how-to-run-it)
4. [Using the Menu](#5-using-the-menu)
5. [Example Session](#6-example-session)
6. [Data Structure](#7-data-structure)
7. [Input Validation](#8-input-validation)
8. [How the Code Is Organised](#9-how-the-code-is-organised)
9. [Known Limitations](#10-known-limitations)
10. [Future Improvements](#11-future-improvements)
11. [What I Learned](#12-what-i-learned)

## 3. Features

- Register a new student with checked input
- Display all records as a neat table
- Search for a student by ID and first name
- Update any single detail of an existing student
- Delete a student, with a yes/no confirmation first
- Ten sample students already loaded, so the program can be tested straight away

## 4. How to Run It

1. Go to [Google Colab](https://colab.research.google.com) and create a new notebook.
2. Paste the full script into one code cell.
3. Press the play button, or use Shift + Enter.
4. The menu appears below the cell. Type your choice into the input box and press Enter.

Pandas is already installed in Colab. If you ever get an import error, run `!pip install pandas` in a separate cell and try again.

> **Tip:** Colab shows one input box at a time. If the program looks frozen, scroll to the bottom of the cell output and the box will be there.

## 5. Using the Menu

| Option | What it does |
|--------|--------------|
| 1 | Register a new student |
| 2 | Display all students |
| 3 | Search for a student |
| 4 | Update a student's details |
| 5 | Delete a student |
| 6 | Exit the program |

Any input other than 1 to 5 also closes the program.

**Searching, updating and deleting** all work the same way at the start: you enter the student's ID and first name, and both have to match the same record. If they don't, the program says "Record not found!".

**Updating** then offers a second menu where you pick which detail to change: first name, last name, grade, contact, nationality or address. Choosing 7 takes you back out.

**Deleting** shows the matching record first and asks for confirmation (y/n) before removing anything.

## 6. Example Session

Searching for one of the sample students:

```
Enter your choice: 3
****Search Student****
Enter Stuudent Id: 201
Enter the First name: Oliver

     F_name L_name grade      contact nationality    address
id
201  Oliver  Smith    A*  07912345678     British  London, UK
```

## 7. Data Structure

Records are stored in a list called `student_record`. Each student is one dictionary:

```python
{"id": 201, "F_name": "Oliver", "L_name": "Smith", "grade": "A*",
 "contact": "07912345678", "nationality": "British", "address": "London, UK"}
```

| Field | Type | Example |
|-------|------|---------|
| `id` | integer | 201 |
| `F_name` | string | Oliver |
| `L_name` | string | Smith |
| `grade` | string | A* |
| `contact` | string | 07912345678 |
| `nationality` | string | British |
| `address` | string | London, UK |

The contact number is stored as a string on purpose. If it were an integer, the leading zero would be lost.

## 8. Input Validation

Every field is checked when a student is registered. If the input is wrong, the program asks again instead of crashing.

| Field | Rule |
|-------|------|
| ID | Digits only, and must not already exist |
| First name | Letters only |
| Last name | Letters only |
| Nationality | Letters only |
| Grade | One of A*, A, B, C, D, E, U (not case-sensitive) |
| Contact | Digits only, exactly 11 digits |
| Address | Cannot be empty |

Names, nationality and address are title-cased automatically, and grades are converted to upper case, so the data stays consistent.

## 9. How the Code Is Organised

- **`student_record`**: the list at the top that acts as the database.
- **`Student` class**: holds the menu loop (`menu`) and the registration logic (`register_student`). Creating a `Student` object at the bottom of the script starts the program.
- **Other methods**: `Display_all_record`, `search_student`, `update_student` and `delete_record` are written as separate functions and then attached to the class afterwards (for example `Student.search_student = search_student`). This was a practical choice because I built the program in Colab one cell at a time.
- **pandas**: used to turn the dictionaries into a readable table for display and search results.

## 10. Known Limitations

I want to be upfront about what isn't perfect yet:

- **Data is not saved.** Everything lives in memory, so records go back to the original ten when the session ends or the cell is rerun.
- **Updating is not validated.** The update menu accepts any value, so an invalid grade or a short phone number could be entered there even though registration would reject it.
- **Search is limited.** It only works with ID plus first name, not last name, grade or partial matches.
- **Menu handling is strict.** A wrong choice closes the program rather than showing an error message.

## 11. Future Improvements

- Save and load records using a CSV or JSON file, or a SQLite database
- Reuse the registration checks in the update option
- Put all methods inside the class body for cleaner structure
- Add search by last name, grade or nationality
- Add sorting, for example by grade or surname

## 12. What I Learned

Working on this project helped me understand how to structure a program around a menu loop, how to validate user input properly, and how dictionaries inside a list can work like a simple database. It also showed me why data persistence matters, since losing every record when the program stops makes it clear that a real system needs proper storage.

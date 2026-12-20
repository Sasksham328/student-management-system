# Student Management System

A simple command-line application written in Python for managing student records. It supports registering, displaying, searching, updating and deleting students through an interactive menu.

## Features

- **Register Student**: add a new student with validated input
- **Display All Students**: show every record as a table (powered by pandas)
- **Search Student**: find a record by student ID and first name
- **Update Student**: edit any field of an existing record
- **Delete Student**: remove a record after a confirmation prompt
- **Pre-loaded sample data**: 10 example students (IDs 201-210) so you can try it straight away

## Requirements

- Python 3.7 or newer
- [pandas](https://pandas.pydata.org/)

Install the dependency with:

```bash
pip install pandas
```

## Getting Started

1. Save the code as `student_management.py`.
2. Run it from the terminal:

```bash
python student_management.py
```

The menu appears immediately:

```
1. Register Student
2. Display All Student
3. Search Student
4. Update Student
5. Delete Student
6. Exit

Enter your choice:
```

> Entering `6` (or any value other than 1-5) exits the program.

## Student Record Fields

| Field         | Description                         | Validation on registration                |
|---------------|-------------------------------------|-------------------------------------------|
| `id`          | Unique student ID                   | Digits only, must not already exist       |
| `F_name`      | First name                          | Letters only                              |
| `L_name`      | Last name                           | Letters only                              |
| `nationality` | Nationality                         | Letters only                              |
| `grade`       | Grade                               | One of `A*`, `A`, `B`, `C`, `D`, `E`, `U` |
| `contact`     | Phone number                        | Digits only, exactly 11 digits            |
| `address`     | Address                             | Must not be empty                         |

Names, nationality and address are automatically converted to title case, and grades to upper case.

## Usage Guide

### 1. Register Student
Follow the prompts for ID, first name, last name, nationality, grade, contact and address. Invalid entries are rejected and you are asked again.

### 2. Display All Students
Prints all records in a table, indexed by student ID.

### 3. Search Student
Enter the student's **ID** and **first name**. Both must match for the record to be shown.

### 4. Update Student
Find the student (ID + first name), then choose which field to change:

```
1: F_name   2: L_name   3: grade
4: contact  5: nationality  6: address  7: Exit
```

### 5. Delete Student
Find the student (ID + first name), then confirm with `y` to delete or `n` to cancel.

## Project Structure

The program is a single file containing:

- `student_record`: a list of dictionaries that acts as the in-memory database
- `Student` class: holds the menu loop and the registration logic
- `Display_all_record`, `search_student`, `update_student`, `delete_record`: functions attached to the `Student` class after it is defined

## Known Limitations

- **No persistence**: data lives in memory only, so all changes are lost when the program exits. Saving to a CSV or JSON file, or a database such as SQLite, would be a natural next step.
- **No validation when updating**: the update option accepts any value, unlike registration (e.g. an invalid grade or phone number would be accepted).
- **Search requires both ID and first name**: there is no search by last name or partial match.
- **Menu exit behaviour**: any invalid menu choice exits the program rather than showing an error.
- **Pandas is imported mid-file**: it works, but moving `import pandas as pd` to the top of the file is cleaner.

## Possible Improvements

- Save and load records from a file
- Reuse the registration validation inside the update option
- Define all methods inside the `Student` class instead of attaching them afterwards
- Add search by last name, grade or nationality
- Add sorting options for the display view

## License

This project is free to use and modify for learning purposes.

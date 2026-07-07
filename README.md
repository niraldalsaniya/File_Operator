# 📖 Journal Manager (Python)

## Project Description
Journal Manager is a simple command-line Python application that allows users to manage personal journal entries. The program stores all entries in a text file (`entries.txt`) with the current date and time.

---

# Features

### 1. Add a New Entry
- Enter a journal note.
- The program automatically records the current date and time.
- The entry is saved in `entries.txt`.

---

### 2. View All Entries
- Displays every journal entry stored in the file.
- Shows the timestamp along with each entry.

---

### 3. Search an Entry
- Search for a specific word or sentence.
- Displays matching journal entries.

---

### 4. Delete All Entries
- Asks for confirmation before deleting.
- If the user enters **YES**, all entries are permanently deleted.
- If the user enters anything else, deletion is cancelled.

---

### 5. Exit
- Closes the Journal Manager application.

---

# Technologies Used

- Python 3
- File Handling
- Match-Case Statement
- Datetime Module

---

# Files

```
Project Folder
│
├── journal_manager.py
├── entries.txt
└── README.md
```

---

# How to Run

1. Install Python 3.
2. Save the program as `journal_manager.py`.
3. Open Terminal or Command Prompt.
4. Run the following command:

```bash
python journal_manager.py
```

---

# Menu

```
----- JOURNAL MANAGER -----

1. Add a new entry
2. View all entries
3. Search any entry
4. Delete all entries
5. Exit
```

---

# Sample Output

### Add Entry

```
Enter your choice: 1
Enter your entry:
My first journal entry

Entry is successfully added.
```

### View Entries

```
Your journal found entries:

[2026-07-07 16:52:21]
My first journal entry
```

### Search Entry

```
Enter your searching entry:
first

My first journal entry
```

### Delete Entries

```
ARE YOU SURE ALL THE ENTRIES DELETE? (YES/NO)

YES

All journal entries deleted successfully.
```

---

# Learning Concepts

This project demonstrates:

- Python File Handling
- Reading and Writing Files
- Exception Handling (`try-except`)
- Loops (`while`)
- Conditional Statements
- Match-Case
- Datetime Module
- User Input Handling

---

# Future Improvements

- Edit an existing journal entry.
- Delete a single entry.
- Search by date.
- Password protection.
- Store entries in JSON or SQLite database.
- Export journal to PDF.

---

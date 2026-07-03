
Video-link :- https://drive.google.com/file/d/1vle8XqjpknGhifmBRvIWr2lmo7useg2z/view?usp=sharing

GDB Link :- https://onlinegdb.com/9DwxnlfPF

# Library Management System

A simple console-based Library Management System written in C++ that demonstrates object-oriented programming concepts such as **inheritance**, **polymorphism**, **abstraction**, and **encapsulation**.

## Features

- Add new Books and DVDs to the library
- Display details of all items in the library
- Search for an item by title
- Check out an item
- Return an item
- Basic exception handling for invalid input

## Class Design

### `LibraryItem` (Abstract Base Class)
Holds common attributes shared by all library items:
- `title`
- `author`
- `dueDate`

Declares pure virtual functions that must be implemented by derived classes:
- `checkOut()`
- `returnItem()`
- `displayDetails()`

Also provides getter and setter methods for its attributes.

### `Book` (Derived from `LibraryItem`)
Adds:
- `isbn`
- `isCheckedOut`

Implements checkout/return logic and displays book-specific details (Title, Author, ISBN, Due Date).

### `DVD` (Derived from `LibraryItem`)
Adds:
- `duration` (in minutes)
- `isCheckedOut`

Implements checkout/return logic and displays DVD-specific details (Title, Director, Duration, Due Date).

## Menu Options

```
1. Add Book
2. Add DVD
3. Display All Items
4. Search Item by Title
5. Check Out Item
6. Return Item
7. Exit
```

## How It Works

- The `main()` function uses an array of `LibraryItem*` pointers to store up to 100 items, demonstrating **runtime polymorphism** — each item calls its own overridden version of `displayDetails()`, `checkOut()`, and `returnItem()`.
- Input validation is handled using `try/catch` blocks:
  - An empty ISBN when adding a Book throws an error.
  - A non-positive duration when adding a DVD throws an error.
  - An out-of-range item index during checkout/return throws an error.
- On exit, all dynamically allocated items are properly deleted to avoid memory leaks.

## Requirements

- A C++ compiler supporting C++11 or later (e.g., `g++`)

## Build & Run

```bash
g++ -o library_system main.cpp
./library_system
```

On Windows (using g++ / MinGW):

```bash
g++ -o library_system.exe main.cpp
library_system.exe
```

## Example Usage

```
====== Library Management System ======
1. Add Book
2. Add DVD
3. Display All Items
4. Search Item by Title
5. Check Out Item
6. Return Item
7. Exit
Enter your choice: 1
Enter Title: The Hobbit
Enter Author: J.R.R. Tolkien
Enter Due Date: 2026-08-01
Enter ISBN: 978-0-618-00221-4
Book added successfully!
```


## License

This project is provided as-is for educational purposes.

# Library Book Access Using Semaphore

A console-based library resource simulation written in C++. The application models five available book copies and controls access to them using a counting semaphore.

## Features

- Manual book borrowing using a student ID
- Manual book returning
- Duplicate-borrow prevention for the same student
- Validation for return requests without an active loan
- Automated multithreaded borrowing and returning simulation
- Five-copy resource limit
- Safe handling of unavailable books without deadlocking the menu

## Concurrency concepts demonstrated

- `std::counting_semaphore<5>` to represent five book copies
- `std::thread` for the automated simulation
- `std::mutex` and `std::lock_guard` for synchronized console output and loan tracking
- Non-blocking `try_acquire()` for manual requests
- Thread joining for clean simulation completion

## How to run

This project requires a C++20-compatible compiler because it uses `std::counting_semaphore`.

```bash
g++ -std=c++20 -Wall -Wextra -pedantic -pthread library.cpp -o library.exe
.\library.exe
```

Choose an option from the menu. Before starting the automated simulation, return any books borrowed through the manual menu.

## Repository

https://github.com/GeneAr4go/C-_Library-Book-Access_Semaphore

LibTrack: Library Management System

What the code does
LibTrack is a menu based Python program that manages the books and the
lending work of a small university library. The user runs libtrack.py and
chooses an option from a menu of 12 options. All data is saved in CSV
files, so it is not lost when the program is closed.

Main features
- Add, remove, view and search books (by ID, title or author)
- Duplicate book ID is rejected, same title and author gives a warning
- Issue a book only if a copy is available, due date = issue date + 14 days
- Return a book and calculate the overdue fine (Rs. 5 for every late day)
- Reservation queue, first come first served, for books with no free copy
- Reports: low stock books (1 or fewer copies) and most issued books

How it works
- load_records() and save_records() read and write the CSV files
- Available copies = total copies - loans that are not returned yet
- calculate_fine() subtracts the due date from the return date and
  multiplies the overdue days by 5
- The main() function shows the menu in a loop until the user selects Exit
- Wrong input (empty text, wrong number, invalid phone) is checked and
  the user is asked again

Files used
- books.csv, loans.csv, reservations.csv (created automatically)

How to run
python libtrack.py

Python concepts used
Variables, if/else, loops, lists and dictionaries, functions, file
handling (csv module), exception handling (try/except), datetime module

How I tested
- Added a book, then added the same ID again: duplicate rejected
- Typed abc as menu choice: error shown, program continued
- Returned a loan 6 days late: Overdue days 6, Fine Rs. 30
- Reserved a book with no copies: waiting-list position 1

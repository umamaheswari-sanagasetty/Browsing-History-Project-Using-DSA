# Browser History Management System Using Python

## Project Overview

The Browser History Management System is a menu-driven Python application developed using the Stack data structure. It simulates basic browser navigation by allowing users to visit websites, move backward and forward through browsing history, and display previously visited websites.

## Features

- Visit Website: Visit a new website and update the browsing history.
- Back Navigation: Navigate to the previously visited website.
- Forward Navigation: Move forward to the next website.
- Display History: View browsing history, including previous, current and forward websites.
- Clear Forward History: Automatically clears forward history when a new website is visited.
- Exit: Exit the application.

## Technologies Used

- Python
- Data Structures and Algorithms (DSA)
- Stack Data Structure
- Python Lists
- File Handling

## DSA Concepts Used

- Stack
- LIFO (Last In, First Out)
- append() – Adds an element to the stack.
- pop() – Removes and returns the top element.
- clear() – Removes all elements from a list.
- Conditional Statements
- While Loop

## How It Works

1. The application displays a menu with browser navigation options.
2. When a user visits a new website, the current website is pushed onto the Back stack.
3. When the user selects Back, the current website is moved to the Forward stack and the previous website becomes current.
4. When the user selects Forward, the current website is moved to the Back stack and the next website becomes current.
5. When a new website is visited, the Forward stack is cleared.
6. The Display History option saves the navigation history into a text file and displays its contents.

## How to Run the Project

1. Download or clone this repository.
2. Open the project folder in Visual Studio Code.
3. Make sure Python is installed.
4. Run the Python file:

bash
python browsing_history.py


5. Select an option from the displayed menu.

## Sample Menu

text
1. Visit
2. Back
3. Forward
4. Display History
5. Exit


## File Handling

The project uses a text file named `history.txt` to store and display the browsing history.

Note: The history file is created or overwritten when the Display History option is selected. The application currently maintains navigation stacks in memory during execution.

## Future Enhancements

- Save browsing history automatically.
- Load previously saved history when the application restarts.
- Add timestamps for website visits.
- Implement a graphical user interface (GUI).
- Improve input validation and error handling.

## Author

Developed as a Python DSA project to understand Stack operations and their practical application in browser navigation.
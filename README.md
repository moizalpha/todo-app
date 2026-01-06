# Console Todo Application

A simple console-based Todo application in Python with in-memory storage.

## Features

- Add new tasks with auto-incremented IDs
- View all tasks with their ID, title, and completion status
- Update task titles
- Delete tasks
- Mark tasks as complete/incomplete
- Menu-driven interface

## Prerequisites

- Python 3.6 or higher

## Setup and Installation

1. Clone or download the repository
2. Navigate to the project directory
3. Ensure Python 3.x is installed and accessible from command line

## Running the Application

1. Navigate to the project root directory
2. Run the application:
   ```bash
   python -m src.todo_app.main
   ```
   or
   ```bash
   python src/todo_app/main.py
   ```

## Using the Application

The application presents a menu with the following options:

1. **Add Task**: Creates a new task with a title and auto-incremented ID
2. **View Tasks**: Displays all tasks with their ID, title, and completion status
3. **Update Task**: Changes the title of an existing task
4. **Delete Task**: Removes a task from the list
5. **Mark Complete**: Toggles the completion status of a task
6. **Exit**: Closes the application

## Error Handling

The application handles the following error conditions gracefully:

- Invalid menu selections: Prompts user to try again
- Invalid task IDs: Displays error message and returns to menu
- Empty task titles: Prompts user to enter a valid title
- Non-numeric inputs where numbers are expected: Displays error message and returns to menu# todo-app

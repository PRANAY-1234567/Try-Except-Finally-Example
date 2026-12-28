

<img width="658" height="719" alt="image" src="https://github.com/user-attachments/assets/0034e940-3f51-40e5-a880-76b7585353af" />
# Try-Except-Finally in Python

## Overview
This project demonstrates the use of Python's `try`, `except`, and `finally` blocks for exception handling.

The program performs a simple division operation inside the `try` block. If an error occurs, the `except` block handles it. The `finally` block executes whether an exception occurs or not.

## Features
- Demonstrates the `try` block.
- Handles errors using the `except` block.
- Uses the `finally` block for code that must always execute.
- Performs a simple division operation.

## Technologies Used
- **Programming Language:** Python
- **Concepts:** Exception Handling, Try, Except, Finally

## Code

```python
try:
    print("Try block running")
    x = 10 / 2

except:
    print("Error occurred")

finally:
    print("This will always run")
```

## How to Run

1. Make sure Python is installed.
2. Clone the repository:

   ```bash
   git clone <your-repository-url>
   ```

3. Open the project folder.
4. Run the Python file:

   ```bash
   python main.py
   ```

## Example Output

```text
Try block running
This will always run
```

## Understanding the Code

| Block | Purpose |
|---|---|
| `try` | Executes the code that might cause an error. |
| `except` | Handles an exception if one occurs. |
| `finally` | Executes whether an exception occurs or not. |

## Learning Outcomes
- Understanding the working of `try-except-finally`.
- Learning how Python handles exceptions.
- Understanding why the `finally` block is used.
- Learning how to write code that executes cleanup operations even when errors occur.

## Author
Pranay Vishwanath Jadhao

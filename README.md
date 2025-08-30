# ASSIGNMENT4
TASK 1
- try:
Begins a block that may raise an exception.
- with open('sample.txt', 'r') as file:
Opens the file in read mode. The with statement ensures the file is automatically closed after reading.
- print("Reading file content:")
Displays a message before printing the file's contents.
- for line_number, line in enumerate(file, start=1):
Loops through each line in the file, using enumerate() to track line numbers starting from 1.
- print(f"Line {line_number}: {line.strip()}")
Prints each line with its number, removing extra whitespace or newline characters using .strip().
- except FileNotFoundError:
If the file doesn’t exist, this block catches the error.
- print("Error: The file 'sample.txt' was not found.")
Displays a user-friendly error message instead of crashing.


TASK 2
 First, the user inputs text, such as "Hello, python!", which will be written to a file named output.txt.
 Then, additional text like "Learning file handling in python." is appended to the same file.
 Finally, the content of output.txt is read and displayed, showing the combined text.

AIM:
Perform create, read, update and delete operations on files using the Node.js fs module.

ALGORITHM:
1. Execute the program and verify the messages and file state.
2. Place file operations inside try/catch so that errors are handled.
3. Use unlink() to delete the file.
4. Read the file again and display the updated contents.
5. Use appendFile() to add new text to the existing file.
6. Use readFile() to read the file contents and display them.
7. Use writeFile() to create the file and write initial text into it.
8. Declare a file name, for example notes.txt.
9. Start the program and import the promise-based file-system functions.

RESULT:
The terminal displays “File created”, the original content, the updated content, and “File deleted”. The file is created and removed during the program run. To inspect it manually, temporarily comment out the unlink() statement.
# Level 6

Level Goal

The password for the next level is stored in a file somewhere under the inhere directory and has all of the following properties:

human-readable
1033 bytes in size
not executable

## Answer

Make a connection.

Go in the `inhere` folder. There are multiple subfolders. We can use the `find`:

```
find . -type f -size 1033c ! -executable
```

- `.` means current folder
- `-type f` searches for files
- `-size 1033c` means 1033 bytes
- `! executable` means not executable

This returns the file .file2 in folder maybehere07. We can read that file:

```
cat ./maybehere07/.file2
```

This returns the password.

# Level 10

Level Goal

The password for the next level is stored in the file data.txt in one of the few human-readable strings, preceded by several ‘=’ characters.

## Answer

Make a connection.

Since the `data.txt` has some unreadable strings, we can use the `strings` function to convert this to human-readable strings following with a `grep` to find the password:

```
strings data.txt | grep '='
```

The password is shown.

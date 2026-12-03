# Level 12

Level Goal

The password for the next level is stored in the file data.txt, where all lowercase (a-z) and uppercase (A-Z) letters have been rotated by 13 positions

## Answer

Make a connection.

To rotate the letters we can use the `tr` function which means translate. For this we use rot13 which is like this:

```
cat data.txt | tr 'A-Za-z' 'N-ZA-Mn-za-m'
```

This returns the password.

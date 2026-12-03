# Level 8

Level Goal

The password for the next level is stored in the file data.txt next to the word millionth

## Answer

Make a connection.

In the directory is a file called `data.txt`. With function `grep` we can get the line with includes the word:

```
cat data.txt | grep 'millionth'
```

This also returns the password


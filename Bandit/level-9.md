# Level 9

Level Goal

The password for the next level is stored in the file data.txt and is the only line of text that occurs only once

## Answer

Make a connection.

First we `sort` the data and `uniq -u` to only get unique rows which happens once:

```
sort data.txt | uniq -u
```

This returns the password.


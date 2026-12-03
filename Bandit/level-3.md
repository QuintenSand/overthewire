# Level 3

Level Goal

The password for the next level is stored in a file called --spaces in this filename-- located in the home directory

## Answer

First connect

```
ssh bandit2@bandit.labs.overthewire.org -p 2220
```

Use password of previous level.

To cat a file with spaces, we can use quotes.

```
cat ./'--spaces in this filename--'
```

This returns the password for next level.

# Level 1

Level Goal

The password for the next level is stored in a file called readme located in the home directory. Use this password to log into bandit1 using SSH. Whenever you find a password for a level, use SSH (on port 2220) to log into that level and continue the game.

## Answer

```
ls
```

returns readme file

```
cat readme
```

shows the password. use this to log into bandit1 using SSH.

```                                                                           │
exit
```
connect and login with password found in readme.

```
ssh bandit1@bandit.labs.overthewire.org -p 2220
```

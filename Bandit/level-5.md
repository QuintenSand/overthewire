# Level 5

Level Goal

The password for the next level is stored in the only human-readable file in the inhere directory. Tip: if your terminal is messed up, try the “reset” command.

## Answer

Connect to the level.

Go to folder `inhere` again. With `ls` we can see there are 10 files mentioned. Using a for loop we can cat each file and see their output.

```
for f in ./*; do cat "$f"; echo; done
```

The `*` is used to get all file names in current folder. In one of the files is the password.

# Level 4

Level Goal

The password for the next level is stored in a hidden file in the inhere directory.

## Answer

Connect to the level.

`inhere` is a folder. We can use `cd inhere` to go in that folder.

Apparently with just `ls` we see no files. Actually there are some hidden files. We can see this with:

```
ls -a
```

This returns the hidden file `...Hiding-From-You`.

```
cat ./...Hiding-From-You
```

Returns the password.




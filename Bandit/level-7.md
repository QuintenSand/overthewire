# Level 7

Level Goal

The password for the next level is stored somewhere on the server and has all of the following properties:

owned by user bandit7
owned by group bandit6
33 bytes in size

## Answer

Make a connection.

Again we can use the `find` function:

```
find / -type f -user bandit7 -group bandit6 -size 33c 2>/dev/null

```

This time we have different arguments:

- `-user` to find the user of the file
- `-group` to find the group of the file
- `2>/dev/null` is used to remove error messages from the output

This returns one path with the password:

```
cat /var/lib/dpkg/info/bandit7.password
```

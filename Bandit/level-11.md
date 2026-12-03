# Level 11


Level Goal

The password for the next level is stored in the file data.txt, which contains base64 encoded data

## Answer

Make a connection.

We can use the `base64` function to see the password:

```
base64 -d data.txt
```

This returns the password.

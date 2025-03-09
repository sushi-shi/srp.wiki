The client starts by sending a message with the following structure:

```
+--------+--------+------------+----------+
|  0x01  |  elen  |   email    | "0.100b" |
+--------+--------+------------+----------+
0x0      0x1      0x2          + elen     + 0x6 
```

* `elen`: u8 - The length of the email (note that email length also cannot exceed 31 for v0.100b).

The server responds with one byte describing the status of the account:

```
???
0xB - Requires authentication
???
```

On `0xB` the client responds with:

```
+--------+----------+
|  plen  | password |
+--------+----------+
0x0      0x1        + plen
```
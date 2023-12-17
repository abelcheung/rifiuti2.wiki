Both programs return 0 on success, and greater than 0 if error occurs.

In particular, `rifiuti-vista` would return non-zero
status when error is encountered in _any_ of the index files.

| Status |                 Description                  |
| ------ | -------------------------------------------- |
| 1      | Wrong command line argument                  |
| 2      | Error when opening file or directory         |
| 3      | Recycle bin data fails basic validation      |
| 4      | Error when writing output to file            |
| 5      | User supplied wrong encoding for legacy path |
| 6      | Live system probation failed                 |

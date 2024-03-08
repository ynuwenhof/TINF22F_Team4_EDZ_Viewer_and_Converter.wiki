## Changelog

| Version | Date        | Author          | Comment                                                                           |
|---------|-------------|-----------------|-----------------------------------------------------------------------------------| 
| 0.1     | 08.03.2024  | Mustafa Sahin   | Create first draft                                                                |


---

## MOD.01 SQLite

This database structure is designed to link IDs with file paths. The table structure in the database for `file` looks as follows:

| ID  | Path            | Expires              |
|-----|-----------------|----------------------|
| 0   | "/path/to/file0" | 2024-03-09 23:03:59 |
| 1   | "/path/to/file1" | 2024-03-09 23:59:59 |

The table schema is defined with the following types:

| Name    | Type     |
|---------|----------|
| ID      | INTEGER  |
| Path    | TEXT     |
| Expires | DATETIME |

The `ID` is essential for authentication in the backend, allowing the associated file to be found and displayed.  
The `Path` specifies the path to the file.  
`Expires` indicates the latest time by which the files should be deleted.

## MOD.02 Node.JS

Node.js is used for the backend. The tasks include securing the EDZ file, converting EDZ to AASX, outputting important information for the EDZ viewer, and authenticating access with a token.  
Data exchange is done through a REST API using the express module.  

The backend consists of 3 components:
* `app.js` (main file)
* `file.js`
* `token.js`

The reason for dividing the code into 3 files is for clarity. Thus, all functions related to the API are in `app.js`, for EDZ file processing in `file.js`, and for token usage in `token.js`.



## MOD.03 Angular

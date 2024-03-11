## Changelog

| Version | Date        | Author          | Comment                                                                           |
|---------|-------------|-----------------|-----------------------------------------------------------------------------------| 
| 0.1     | 08.03.2024  | Mustafa Sahin   | Create first draft                                                                |
| 0.2     | 08.03.2024  | Mustafa Sahin   | Add MOD.01 SQLite                                                                 |
| 0.3     | 08.03.2024  | Mustafa Sahin   | Add MOD.02 Node.JS / app.js                                                       |
| 0.4     | 11.03.2024  | Mustafa Sahin   | Add MOD.02 Node.JS / token.js                                                       |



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

### app.js (REST API):
Here, communication with the frontend is handled, and functions from other files are also utilized.

#### POST `/api/post/file`:
This interface is designed to send the EDZ file to the backend.  
First, an entry is created in the SQLite table, which automatically returns an ID.  
The file is then saved in the directory `./Files/{id}/File.edz`.  
As a JSON response, the frontend receives a jwt-token valid for the file and all the information needed for the visualization of the file.

#### GET `/api/get/file`:
In this API, the token and the path of a file to be viewed are passed from the frontend.  
First, it is checked whether the token is valid; if so, the associated ID is provided.  
After authentication, the content of the requested file is returned as a response.

#### GET `/api/get/convert`:
This API is designed to convert the previously uploaded EDZ file into AASX format. The resulting file is then saved under `./Files/{id}/File.aasx`.

#### GET `/api/get/downloadAASX`:
This GET request allows downloading the AASX file, which is stored here: `./Files/{id}/File.aasx`.

### token.js:

The functions in `token.js` are used to generate and verify tokens.
These functions ensure that one can only access the files they have uploaded.

#### generateToken(fileID):
This function generates a JWT token in which a `fileID` and an expiration date are stored. This `fileID` is created by SQLite's `AUTO_INCREMENT`.

#### verifyToken(token):
The verification of the JWT token is done by checking its validity and by decrypting the `fileID`. Through this `fileID`, it can be ensured that only individuals with the correct token can access the correct file.



## MOD.03 Angular

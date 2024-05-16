## Changelog

| Version | Date        | Author          | Comment                                                                           |
|---------|-------------|-----------------|-----------------------------------------------------------------------------------| 
| 0.1     | 08.03.2024  | Fabian Sigmund  | Create first draft                                                                |
| 0.2     | 08.03.2024  | Fabian Sigmund  | Add test cases with results                                                       |


# Test Case Documentation

## Introduction
This documentation details the test cases conducted for the project, which involves the implementation of a viewer for EDZ files and their conversion into AASX files. Four test cases were designed and successfully executed.

## Test Cases

### Test Case 1: Uploading EDZ Files

**Objective**: To test the uploading of eight correct EDZ files via the frontend.

**Procedure**:
1. Manually upload eight different EDZ files through the frontend.
2. Check for backend response for each file upload.

**Expected Result**:
- The backend should confirm each uploaded file with a `completed` status.
- All files are successfully uploaded without any errors.

**Outcome**:
- Confirmed that all eight EDZ files were successfully uploaded and marked as `completed` by the backend.

### Test Case 2: Viewer Display

**Objective**: To verify the correct display of EDZ files in the viewer.

**Procedure**:
1. Open the viewer in the frontend.
2. Manually verify the attributes of the EDZ files based on the XML parts of the files.

**Expected Result**:
- The viewer correctly displays all files.
- Attributes match those in the EDZ XML parts.

**Outcome**:
- Confirmed that the viewer correctly displays all eight files and the attributes are accurately represented.

### Test Case 3: Conversion to AASX and Display in AASX-Explorer

**Objective**: To test the conversion of EDZ files into AASX files and their correct display in AASX-Explorer.

**Procedure**:
1. Convert the eight EDZ files into AASX files.
2. Open and inspect the AASX files in AASX-Explorer.

**Expected Result**:
- The conversion completes successfully, and each file is marked as `completed`.
- AASX files are correctly displayed in AASX-Explorer without any error messages and with the correct properties and submodules.

**Outcome**:
- Confirmed that all eight converted AASX files are correctly displayed in AASX-Explorer.

### Test Case 4: Detection of Faulty EDZ Files

**Objective**: To check the backend's error detection when submitting a faulty EDZ file.

**Procedure**:
1. Upload a faulty EDZ file via the frontend.
2. Check for the backend's response.

**Expected Result**:
- The backend recognizes the faulty file and returns a `failed` status.

**Outcome**:
- Confirmed that the backend correctly identified the faulty EDZ file and marked it as `failed`.

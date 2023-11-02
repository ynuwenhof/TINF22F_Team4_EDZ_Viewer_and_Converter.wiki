## Changelog

| Version | Date        | Author          | Comment                                                                           |
|---------|-------------|-----------------|-----------------------------------------------------------------------------------| 
| 0.1     | 01.11.2023  | Zhouyi Xu       | Create first draft                                                                |
| 0.2     | 01.11.2023  | Zhouyi Xu       | Add Product Requirements                                                          |
| 0.3     | 01.11.2023  | Zhouyi Xu       | Add Non-functional Requirements                                                   |
| 0.4     | 01.11.2023  | Zhouyi Xu       | Add Analysis of Existing Solutions                                                |
| 0.5     | 02.11.2023  | Mustafa Sahin   | Add Product Environment                                                           |
| 0.6     | 02.11.2023  | Mustafa Sahin   | Add Purpose                                                                       |



## Purpose

The main goal of this project is to establish a clear and comprehensive set of requirements that govern the development and behavior of the software system. This document serves as a reference for developers, testers, and stakeholders, ensuring a shared understanding of the system's functional and non-functional requirements. It outlines the specific features, capabilities, and performance expectations of the software, including its ability to convert files, serving as a foundation for successful system design and implementation.

## Product Environment

The "EDZ Viewer and Converter" will be developed using Angular and will focus on two primary functions: unpacking EDZ files and presenting their contents in a user-friendly interface. This interface will display extracted images and specifications from the files.
Additionally, the software will utilize a server to enable optional conversion of the files into the AASX format. The product environment will be tailored to support Angular development, file handling, and server communication, ensuring efficient processing of EDZ files and seamless user interaction.

## Use Cases

## Product Requirements 

### Default landing page

The application's GUI includes a default landing page where users can import EDZ files. The imported content should be displayed and converted to AASX format.

### File import

The application must support the import of EDZ file types.

### File validation

The system should be capable of detecting incorrect file types when users attempt to import files and display an error message to the user.

### Error handling

The system should have the ability to handle various types of errors, including cases where no entries are found, unexpected errors occur, or incorrect file types are detected. In such situations, it should display an appropriate error message to the user.

### Display content of EDZ files

The application should present the content of EDZ files in a clear and easily readable format for users.

### Convert EDZ to AASX

The application must be able to convert files from the EDZ file type to AASX.

## Non-functional Requirements 

### GUI

The application's user interface is the primary means of interaction for users. After launching the application, the graphical user interface (GUI) should be immediately visible and serve as the central hub for all interactions. The GUI is designed to present imported file content in a clear and easily readable format.

### Usability

The application prioritizes usability through a straightforward layout and a user-centric interface. It is designed to be clear and user-friendly, enabling users to efficiently and satisfactorily accomplish their objectives. Users should intuitively understand how the application works, and online documentation is available for new users to facilitate their understanding. The interface is designed to be intuitive, uncluttered, and easily accessible for all available functions, eliminating the need for additional training or prior experience.

### Reliability

Reliability is achieved through a responsive GUI with high error tolerance and a database that maintains accurate and consistent data.

### Performance

The application aims for immediate responsiveness to user actions. It targets a page load time within Google's recommended 2-second threshold, considering variations due to factors like internet speed and file size. Importing and reading EDZ files should be optimized for the fastest possible performance.

### Compatibility

The application should run smoothly on any browser without requiring additional installations.

## Data Model

## Analysis of Existing Solutions

No existing solutions were found for the conversion of EDZ files to AASX. The absence of comparable software or tools highlights the need to develop a new converter to fulfill this specific requirement.
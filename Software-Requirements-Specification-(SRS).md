## Changelog

| Version | Date        | Author          | Comment                                                                           |
|---------|-------------|-----------------|-----------------------------------------------------------------------------------| 
| 0.1     | 01.11.2023  | Zhouyi Xu       | Create first draft                                                                |
| 0.2     | 01.11.2023  | Zhouyi Xu       | Add Purpose                                                                       |
| 0.3     | 01.11.2023  | Zhouyi Xu       | Add Product Environment                                                           |
| 0.4     | 01.11.2023  | Zhouyi Xu       | Add Use Cases                                                                     |
| 0.5     | 02.11.2023  | Zhouyi Xu       | Add Functional Requirements                                                       |
| 0.6     | 02.11.2023  | Zhouyi Xu       | Add Non-functional Requirements                                                   |
| 0.7     | 02.11.2023  | Zhouyi Xu       | Add Acceptance Criteria                                                           |





## Purpose

The main goal of this project is to establish a clear and comprehensive set of requirements that govern the development and behavior of the software system. This document serves as a reference for developers, testers, and stakeholders, ensuring a shared understanding of the system's functional and non-functional requirements. It outlines the specific features, capabilities, and performance expectations of the software, including its ability to convert files, serving as a foundation for successful system design and implementation.

## Product Environment

The "EDZ Viewer and Converter" will be developed using Angular and will focus on two primary functions: unpacking EDZ files and presenting their contents in a user-friendly interface. This interface will display extracted images and specifications from the files.
Additionally, the software will utilize a server to enable optional conversion of the files into the AASX format. The product environment will be tailored to support Angular development, file handling, and server communication, ensuring efficient processing of EDZ files and seamless user interaction.

## Use Cases

### Converting EDZ files to AASX format

Users should be able to convert EDZ files into the AASX format. The conversation should ensure that the resulting AASX files maintain the integrity and structure of the original EDZ files.

### Viewing and exploring EDZ file structure

Users should be able to view and explore the detailed structure of EDZ files. Upon importing an EDZ file, the system unpacks its contents and presents them in a user-friendly interface and file explorer. This includes displaying images, specifications, and other relevant data in an organized and readable manner, enabling users to thoroughly examine the file's structure and content.

### Downloading AASX file

Users should be able to download the converted AASX files directly through the application. This feature ensures that users have easy access to the converted files for further use.

## Functional Requirements 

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

## Acceptance Criteria

The Application should be considered acceptable when all functional and non-functional requirements are met and all use cases are covered.

### Converting EDZ Files to AASX Format
1. **Successful Conversion**: When a valid EDZ file is uploaded, the system must successfully convert it to the AASX format.
2. **Error Handling**: If the conversion fails for any reason, the system must display an appropriate error message to the user.
3. **Integrity Check**: The converted AASX file must maintain the integrity and structure of the original EDZ file.
4. **Performance**: The conversion process should be optimized for speed, aiming to complete within a reasonable time frame.

### Viewing and Exploring EDZ File Structure
1. **File Unpacking**: Upon importing a valid EDZ file, the system must unpack and display its contents accurately.
2. **Content Display**: The system must present the images, specifications, and other data in a clear and readable format.
3. **Navigation**: Users must be able to easily navigate through the unpacked contents of the EDZ file.
4. **Usability**: The interface should be intuitive and user-friendly, requiring no prior training for users to understand how to explore the file structure.

### Downloading AASX Files
1. **Download Availability**: After successful conversion, the AASX file must be available for download.
2. **Download**: The system must provide a clear and functional download option for the AASX file.
3. **Notification**: The user must be notified that the AASX file is ready for download.
4. **File Integrity**: The downloaded AASX file must be identical to the converted file in terms of structure and content.

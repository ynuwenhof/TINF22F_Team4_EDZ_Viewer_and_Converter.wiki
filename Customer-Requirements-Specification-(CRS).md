## Changelog

| Version | Date        | Author          | Comment                                                   |
|---------|-------------|-----------------|-----------------------------------------------------------|
| 0.1     | 13.10.2023  | Rico Scholz     | Create first draft                                        |
| 0.2     | 13.10.2023  | Rico Scholz     | Add structure and headlines                               |
| 0.3     | 19.10.2023  | Rico Scholz     | Add Goals                                                 |
| 0.4     | 19.10.2023  | Rico Scholz     | Add Product environment                                   |
| 0.5     | 20.10.2023  | Rico Scholz     | Fix formatting                                            |
| 0.6.1   | 20.10.2023  | Rico Scholz     | Add optimization non-functional product characteristic    |
| 0.6.2   | 20.10.2023  | Rico Scholz     | Add accessibility non-functional product characteristic   |
| 0.6.3   | 20.10.2023  | Rico Scholz     | Add browser support non-functional product characteristic |
| 0.6.4   | 20.10.2023  | Rico Scholz     | Add project license non-functional product characteristic |
| 0.7     | 20.10.2023  | Rico Scholz     | Add user group customer requirements specification        |
| 0.8     | 20.10.2023  | Rico Scholz     | Remove reference section                                  |
| 0.9     | 20.10.2023  | Rico Scholz     | Add Product Data                                          |
| 0.10    | 20.10.2023  | Rico Scholz     | Add Features                                              |
| 0.11    | 02.11.2023  | Rico Scholz     | Add Product Usage                                         |

---

## Table of contents

- [1. Goal](#1-goal)
- [2. Product environment](#2-product-environment)
- [3. Product usage](#3-product-usage)
- [4. Features](#4-features)
- [5. Product data](#5-product-data)
- [6. Other Product Characteristics](#6-other-product-characteristics)
- [7. User group](#7-user-group)

## 1. Goal

The aim of this project is to develop an EDZ Viewer and Converter that allows the visualization of proprietary EDZ file formats from EPLAN for ECAD component models and their conversion into the AASX format. This task is of great significance in the context of Industry 4.0 initiatives as the AAS format is increasingly replacing the standard.

### Main Project Objectives

#### 1.1 Analysis of EDZ Package Contents

This involves examining files such as manufacturer.xml, part.xml, and EMA files to gain a comprehensive understanding of their content.

#### 1.2 Design of a Usability Concept for the GUI

Designing a user-friendly graphical user interface that enables users to easily open and visualize EDZ files.

#### 1.3 Definition of a REST API

The definition of a RESTful API facilitates seamless communication between different components of the system.

#### 1.4 Implementation and Testing of Functionality

Implementation of functions that allow users to view EDZ files and convert them into the AASX format. This requires extensive testing to ensure reliability.

#### 1.5 Definition of Translation Rules into AAS and AML Format

Establishing clear translation rules to make the conversion from EDZ to AAS and AML formats precise and consistent.

#### 1.6 Implementation of Storage as AMLX Package

Development of a mechanism to store the converted data in AMLX package format.

#### 1.7 Creation of an Informative Online User Documentation with mkDocs

To assist users in using the tool, a detailed online user documentation is created using mkDocs.

#### 1.8 Hosting of Functionality within the Github Project

The functionality is integrated into the Github project and hosted for easy access by developers and stakeholders.



This goal description serves as a guideline for the project, ensuring that all relevant tasks are carefully planned and executed.

## 2. Product Environment

The "EDZ Viewer and Converter" project will thrive in a well-defined product environment tailored to its specific requirements. This multifaceted environment accommodates several key components:

#### Angular Development

The project's core development framework is Angular, known for its robust capabilities in building dynamic and feature-rich web applications. Utilizing Angular ensures a high level of modularity and maintainability.

#### Secure Website with HTTPS

Security is paramount in the product environment. The project entails the creation of a website that will be secured with HTTPS (Hypertext Transfer Protocol Secure). This encryption protocol ensures data integrity and user privacy, fostering trust among users.

#### REST API Integration

In anticipation of potential interactions with external systems and data sources, the product environment is designed to include a REST API interface. This interface will facilitate seamless communication, allowing the "EDZ Viewer and Converter" to exchange data with external services and components.

## 3. Product Usage

#### User Interfaces:
The user interface of the software is designed user-friendly. It features a clean and self-explaining design, ensuring a smooth and intuitive experience. The design is recognizable, making it easy for users to navigate and interact with the software effortlessly.

#### Functionality:
The primary functionality of the software centers around three key features:
* ##### Viewer: 
Users can view the contents of .EDZ files comprehensively, allowing them to explore all the components contained within the files.
* ##### Conversion and Download:
A button allows users to initiate the conversion of .EDZ files into the .AASX format. Once the conversion is complete, users can conveniently download the resulting file.
* ##### Server Selection:
Users have the ability to modify or choose the server that the software interacts with, providing flexibility in the software's operations.

#### Data Management:
The software's data management is designed with security and efficiency in mind:
* ##### File Acceptance:
The software exclusively accepts .EDZ files, ensuring compatibility and uniformity in the data it processes.
* ##### Data Encryption:
All data transferred from the software to the server is securely encrypted, guaranteeing the confidentiality and integrity of the information during the transfer process. This robust security measure ensures that sensitive data remains protected as it travels to the server for further processing.

## 4. Features

### 4.1 /EDZVC-REQ1/ Default Landing Page - GUI Components

The webpage shall display a graphical user interface (GUI) to the user. This GUI must display every function provided to the user in a simple and intuitive way to ensure user-friendliness. It will be the only way to interact with the application.

### 4.2 /EDZVC-REQ2/ Analysis and Viewer of EDZ Contents

The web application shall have an analysis function to view and list detailed information about the Contents of the EDZ file. The focus is on the manufacturer.xml, part.xml, and EMA files to gain a comprehensive understanding of their content.

### 4.3 /EDZVC-REQ3/ Converting EDZ Files to the AAS(X) and AML Format

Establishing clear translation rules to make the conversion from EDZ to AAS(X) and AML formats precise and consistent.

### 4.4 /EDZVC-REQ4/ Storage of Converted AMLX Files

The converted AAS(X) and AML files shall be downloadable. The downloaded file shall combine the converted files into one AMLX file.

### 4.5 /EDZVC-REQ5/ REST-API Support

The software shall support the V3 Rest-API spezified in https://v3.admin-shell-io.com/swagger/index.html standard for communication between the client and database system.

### 4.6 /EDZVC-REQ6/ Error Display

The software should check whether an error has occurred. If an error occurs, the user should receive an easily readable and understandable error message.

## 5. Product Data

The following lists the data structures of the web application.

### 5.1 /EDZVC-REQ7/ MongoDB Integration

The web application should enable persistent data storage with MongoDB as the database management system used.

## 6. Other Product Characteristics

This section describes the already known non-functional requirements for the product.

### 6.1 /EDZVC-NF1/ Optimization

The website needs to be fine-tuned for optimal user experience, focusing on reducing TCP connection time, Time to First Byte (TTFB), and overall page load duration. As per a [2023 Statista survey](https://www.statista.com/statistics/276115/user-patience-with-website-loading-speeds-on-mobile-phones/), it's crucial to ensure that the page loads within 4 seconds, as going beyond this threshold results in a significant rise in bounce rates.

### 6.2 /EDZVC-NF2/ Accessibility

The user interface must be inclusive, ensuring accessibility for individuals with physical disabilities, situational limitations, and socio-economic constraints on bandwidth and speed when interacting with the website. The Chrome DevTools can be leveraged, specifically the Lighthouse tool, to conduct audits and pinpoint common accessibility issues.

### 6.3 /EDZVC-NF3/ Browser Support

The website's design and functionality should be crafted to accommodate a wide spectrum of contemporary web browsers, thereby offering a seamless and uniform user experience, regardless of the specific browser engine being utilized by visitors.

### 6.4 /EDZVC-NF4/ Project License

The project and all associated tools should adopt a permissive software license, imposing minimal constraints on the software's usage. The preferred license for this project stack is the [MIT](https://opensource.org/license/mit/) license, renowned as one of the most widely accepted permissive software licenses in use today.

## 7. User Group

The user group embraces inclusivity as its core principle, extending membership solely on the basis of individuals' professional backgrounds, their depth of knowledge within the specific subject area, and their technical proficiency. This approach ensures that a diverse community of users, united by their shared passion and competence, contributes to the vibrant exchange of ideas and knowledge within the group, fostering a rich and collaborative environment.
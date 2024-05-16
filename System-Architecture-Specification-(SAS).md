## Changelog

| Version | Date        | Author          | Comment                                                                           |
|---------|-------------|-----------------|-----------------------------------------------------------------------------------| 
| 0.1     | 01.11.2023  | Yannic Nuwenhof | Create first draft                                                                |
| 0.2     | 02.11.2023  | Yannic Nuwenhof | Add Introduction                                                                  |
| 0.3     | 02.11.2023  | Yannic Nuwenhof | Add Architecture                                                                  |
| 0.4     | 02.11.2023  | Yannic Nuwenhof | Add Software Environment                                                          |
| 0.5     | 03.11.2023  | Yannic Nuwenhof | Add heading numbering                                                             |
| 0.6.1   | 03.11.2023  | Yannic Nuwenhof | Add source code availability technical concept                                    |
| 0.6.2   | 03.11.2023  | Yannic Nuwenhof | Add testability technical concept                                                 |
| 0.6.3   | 03.11.2023  | Yannic Nuwenhof | Add deployment technical concept                                                  |
| 0.6.4   | 03.11.2023  | Yannic Nuwenhof | Add persistance technical concept                                                 |
| 0.6.5   | 03.11.2023  | Yannic Nuwenhof | Add logging technical concept                                                     |
| 0.7.1   | 03.11.2023  | Yannic Nuwenhof | Add maintainability quality concept                                               |
| 0.7.2   | 03.11.2023  | Yannic Nuwenhof | Add uptime quality concept                                                        |
| 0.8     | 03.11.2023  | Yannic Nuwenhof | Add system design                                                                 |


## 1. Introduction

The purpose of this document is to provide a detailed description of the system architecture for the "EDZ Viewer and Converter" project. In this document, we will focus on defining the architectural decisions that have been made to ensure the project's success. By detailing the architectural design, this document aims to provide a clear understanding of how the various system components interact and work together to achieve the desired objectives. It also serves as a reference for developers, stakeholders, and anyone involved in the project to ensure a shared vision and common understanding of the system's structure and behavior.

## 2. System Overview

The system offers users a graphical user interface, allowing the viewing and converting of the .EDZ-files. Users have the option to integrate their own files and adding or selecting their personalized server.

#### 2.1 Software Environment

The software environment for this application is as follows:

* ##### 2.1.1 Frontend:
The frontend is developed using the Angular framework. Users can access the GUI using any modern browser that supports the HTML 5 standard.

* ##### 2.1.2 Backend:
The backend operates as a server that is easily accessible through a REST API.

* ##### 2.1.3 Communication:
Both the frontend and backend communicate seamlessly via the REST API.

## 3. Quality Concept

This section describes the concepts for dealing with possible issues that arise during the development process and how to deal with them properly.

### 3.1 Maintainability

To streamline the development process and manage codebase complexity effectively, our project is structured in a way that divides it into multiple components. This architectural approach is instrumental in enhancing development efficiency and reducing the size and complexity of individual codebases.

### 3.2 Uptime

We prioritize and ensure the uptime of our service through the implementation of Docker concepts, specifically by utilizing the "restart-unless stopped" strategy. This approach is instrumental in automatically guaranteeing that the service remains operational, even in the event of unexpected issues or disruptions.

## 4. Architecture

The architecture of the "EDZ Viewer and Converter" application is structured into two key layers, closely intertwined:

#### 4.1 Presentation Layer:
This layer serves as the user interface and is responsible for managing user interactions. It displays data received from the execution layer and forwards requested changes.

#### 4.2 Execution Layer:
In this layer, the majority of complex business logic resides. It receives requests from the presentation layer and responds by returning the expected data. This data is then displayed in the user interface, with the execution layer handling data processing and transformation.

## 5. System Design 

Our application is designed using a clear separation of concerns, adopting a frontend and backend architecture. This architectural approach distinguishes between the presentation layer and the execution layer, ensuring efficiency, maintainability, and flexibility.

- **Frontend (Presentation Layer)**: The frontend component of our application is responsible for presenting the user interface, managing user interactions, and providing an intuitive and visually appealing experience. It focuses on the user experience, including elements like layout, design, and user interactions. Users interact directly with the frontend, making it the face of the application.

- **Backend (Execution Layer)**: The backend, on the other hand, serves as the execution layer. It handles the core functionality of the application, such as data processing, business logic, and database interactions. This layer is responsible for ensuring data accuracy, security, and overall system functionality. It operates behind the scenes, processing requests from the frontend.

To enable communication between the frontend and backend components, we have implemented a RESTful API (Representational State Transfer). This API allows the two layers to interact seamlessly by following the principles of REST, which are well-suited for distributed and scalable systems. 

- **Data Format**: The data exchanged between the frontend and backend is typically formatted as JSON (JavaScript Object Notation). JSON is a lightweight and widely adopted format that is easy for both humans and machines to read and understand. It facilitates efficient data transfer and serialization, ensuring compatibility between the frontend and backend components.

This architectural approach ensures that our application is well-structured, maintainable, and scalable. The separation of concerns between the frontend and backend allows for independent development and updates, while the REST API and JSON data format enable seamless and efficient communication between these components, resulting in a cohesive and responsive user experience.

## 6. Subsystem Specification

## 7. Technical Concepts

### 7.1 Source code availability

The source code for the EDZ viewer is exclusively available on the official GitHub repository. We maintain this repository to ensure that users have access to the most up-to-date and secure version of the software. This approach allows us to provide transparency, track changes, and facilitate community contributions and feedback.

To access the source code for the EDZ viewer, please visit our official GitHub repository [here](https://github.com/FabianSig/TINF22F_Team4_EDZ_Viewer_and_Converter)

### 7.2 Testability

The software comprises a complex structure with various components and routines that work in tandem to deliver its intended functionality. To ensure the reliability and performance of the software, we employ a robust testing framework that rigorously assesses each aspect of the system.

This testing framework plays a pivotal role in our development process, as it systematically evaluates the functionality of individual components, their interactions, and the software as a whole. Through a combination of unit tests, integration tests, and end-to-end tests, we validate that each piece of code performs as expected and is free from errors or unintended behavior.

### 7.3 Deployment

The backend server of our system is designed to be highly scalable, secure, and flexible. To achieve this, we've chosen to build it within a Docker environment and deploy it in a Docker container. This containerization approach offers several advantages, including ease of deployment, efficient resource utilization, and simplified management.

The backend server is not exposed directly to the internet. Instead, it is deployed behind a reverse proxy, which serves as a protective barrier between the server and external requests. 

### 7.4 Persistance

Our backend server is designed to operate efficiently without the need to persist data between browser sessions. We follow a stateless architecture in which any data required to fulfill a request is readily available as read-only data on the server. This approach offers several benefits in terms of simplicity, scalability, and performance.

### 7.5 Logging

In our backend server application, we prioritize error logging as an essential component of our debugging and issue resolution process. Any errors that occur within the application are logged comprehensively to provide a valuable resource for debugging and addressing issues in the future.
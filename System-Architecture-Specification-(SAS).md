## Changelog

| Version | Date        | Author          | Comment                                                                           |
|---------|-------------|-----------------|-----------------------------------------------------------------------------------| 
| 0.1     | 01.11.2023  | Zhouyi Xu       | Create first draft                                                                |
| 0.2     | 02.11.2023  | Mustafa Sahin   | Add Introduction                                                                  |
| 0.3     | 02.11.2023  | Mustafa Sahin   | Add Architecture                                                                  |
| 0.4     | 02.11.2023  | Mustafa Sahin   | Add Software Environment                                                                  |


## Introduction

The purpose of this document is to provide a detailed description of the system architecture for the "EDZ Viewer and Converter" project. In this document, we will focus on defining the architectural decisions that have been made to ensure the project's success. By detailing the architectural design, this document aims to provide a clear understanding of how the various system components interact and work together to achieve the desired objectives. It also serves as a reference for developers, stakeholders, and anyone involved in the project to ensure a shared vision and common understanding of the system's structure and behavior.

## System Overview

The system offers users a graphical user interface, allowing the viewing and converting of the .EDZ-files. Users have the option to integrate their own files and adding or selecting their personalized server.

#### Software Environment

The software environment for this application is as follows:

* ##### Frontend:
The frontend is developed using the Angular framework. Users can access the GUI using any modern browser that supports the HTML 5 standard.

* ##### Backend:
The backend operates as a server that is easily accessible through a REST API.

* ##### Communication:
Both the frontend and backend communicate seamlessly via the REST API.

## Quality Concept

## Architecture

The architecture of the "EDZ Viewer and Converter" application is structured into two key layers, closely intertwined:

#### Presentation Layer:
This layer serves as the user interface and is responsible for managing user interactions. It displays data received from the execution layer and forwards requested changes.

#### Execution Layer:
In this layer, the majority of complex business logic resides. It receives requests from the presentation layer and responds by returning the expected data. This data is then displayed in the user interface, with the execution layer handling data processing and transformation.

## System Design 

## Subsystem Specification

## Technical Concepts
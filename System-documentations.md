## Changelog

| Version | Date        | Author          | Comment                                                                           |
|---------|-------------|-----------------|-----------------------------------------------------------------------------------| 
| 0.1     | 08.03.2024  | Mustafa Sahin   | Create first draft                                                                |
| 0.2     | 27.04.2024  | Zhouyi Xu       | Add System Overview                                                               |
| 0.3     | 27.04.2024  | Zhouyi Xu       | Add Rust Backend                                                                  |
| 0.4     | 27.04.2024  | Zhouyi Xu       | Add MongoDB Database                                                              |
| 0.5     | 27.04.2024  | Zhouyi Xu       | Add Angular Frontend                                                              |
| 0.6     | 27.04.2024  | Zhouyi Xu       | Add File Submission and Analysis Workflow                                         |
| 0.6     | 08.05.2024  | Zhouyi Xu       | Add Project Security and Docker                                                   |


---

This documentation outlines the architecture, components, and functionalities of the EDZ to AASX conversion system. The project aims to provide a seamless solution for visualizing and converting EDZ files to the AASX format. 

## System Overview

The system is comprised of a web server backend written in Rust, utilizing MongoDB for data storage, and an Angular frontend for serving a client view. 
The web backend and database are fully dockerized to ensure easy deployment and scalability, while a reverse proxy ensures secure access to the web backend. 

## Project Security

The project's security is managed through the configuration file "deny.toml". This file is integral to enforcing security measures and ensuring the integrity of the software ecosystem. Below is a brief overview of the security measures implemented through this configuration file:

### License Violations

The `[licenses]` section within "deny.toml" specifies the criteria for permissible software licenses. By defining allowed licenses and clarifying conditions for specific dependencies, the project ensures compliance with licensing requirements. Additionally, a confidence threshold is set to maintain a high level of certainty in identifying licenses, further mitigating the risk of inadvertent license violations.

### Prevention of Known Vulnerabilities

While not explicitly mentioned in the provided configutation file, "deny.toml" can also incorporate mechanisms for mitigating known vulnerabilities in dependencies. This involves integration with vulnerability databases.

### Handling multiple Versions of Dependencies

The [bans] section within "deny.toml" addresses the management of multiple versions of dependencies within the project. Specifically, the parameter multiple-versions is set to "allow", indicating the project's approach to dealing with the coexistence of different versions of the same dependency.

## Docker

The "docker-compose.yml" file manages the deployment of the two web server backend databases services called "rplan" and "mongo". 

Data persistence is ensured through the utilization of Docker volumes. Specifically:

The rplan service mounts the rplan-data volume to persist its data at /data.
The mongo service utilizes volumes (rplan-mongo-data and rplan-mongo-config) to persist MongoDB data and configuration files respectively.
These volumes ensure that the data generated and consumed by the services persists beyond the lifecycle of individual containers, enhancing reliability and facilitating data management within the Docker environment.

## Rust Backend

The Rust backend serves as the core component of the system, handling file parsing, analysis, and database operations. The backend incorporates a tracing layer for detailed logging of server operations, including request paths, methods, and errors. Analyzer threads manage the processing of EDZ files, with the ability to adjust the thread count based on workload. In cases where all threads are actively processing, new EDZ files are queued for processing.

## MongoDB Database

MongoDB is chosen as the database solution due to its flexibility in storing EDZ files with unknown fields. Parsed EDZ files are stored in the database, ensuring data integrity and enabling efficient retrieval for frontend interactions.

## Angular Frontend

The frontend interacts with the backend through API routes, enabling users to upload samples, retrieve sample information, and browse file contents.
Provided API routes are:
* GET /samples returns a list of all submitted samples
* POST /samples upload a sample for analysis
* GET /samples/<sample_hash> get detailed information about a specific sample and its status which might be "completed", "failed", "pending" or "processing"
* GET /samples/<sample_hash>/blob returns a directory listing of the decompressed EDZ file to provide manual browsing through the file
* GET /samples/<sample_hash>/blob/<path> returns either the contents of a file or another sub-directory listing
* GET /samples/<sample_hash>/packages/<package_index> returns the detailed package information about a specific package from a sample

## File Submission and Analysis Workflow:

1. Sample Submission: Upon submitting a sample for analysis, it is dynamically streamed to a temporary file.
2. Duplicate Check: A BLAKE3 hash is generated and compared against the database to prevent duplicate uploads.
3. Queue Processing: If the file is not previously analyzed, it enters a queue for processing by available worker threads.
4. Response Handling: To avoid request blocking, the system returns a response indicating the analysis status, prompting frontend periodic checks.
5. File Processing: A worker thread processes the file, beginning with decompression.
6. Error Handling: Invalid EDZ files are logged as failed, and users are notified accordingly.
7. Database Insertion: Valid files are parsed and inserted into the MongoDB database within a transaction.
8. Transaction Handling: Any failure during the insertion process results in transaction rollback, maintaining database integrity.
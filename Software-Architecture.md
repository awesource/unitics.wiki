## Introduction
#### Purpose
This document contracts a _developer-oriented_ architectural overview of the proposed software system.
A number of different architectural views are used to depict the different aspects of the system and is intended to capture and convey the significant architectural decisions which have been made on the system.

#### Scope
This document is prepared with two disparate points of reference:
 - The Architectural Design Pattern
 - The Architectural Models

## The Architectural Design Pattern
To cater for the distributed nature of the system, a service-oriented path would be taken to materialize the software. A web based API-centric request architecture would be employed for the several parts of the system which as a result of the microservices approach we plan to take, has been broken down into the following distinctive layers:
 - The Data persistence layer
 - The Business logic layer
 - The Interface layer
 - The User Interface layer
 - The UI Plugin layer
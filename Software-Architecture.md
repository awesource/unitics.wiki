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
 - <s>The Data persistence layer</s>
 - [The Business logic layer] (https://github.com/awesource/unitics/wiki/The-Business-Logic-Layer)
 - The Interface layer
 - The User Interface layer

A very brief description of each layer follows below.

#### <s>The Data Persistence Layer</s>
<s>This layer provides an interface for which the storage mechanisms of individual services/components within the entire architecture can be implemented. 
Consider an instance of two concrete components *A* and *B* with entirely different development paradigms such as choice of database and cache store or even programming language with the need to share an endpoint or a certain resource, they need to be able to expose a common interface into their individual data layers.
The Data Persistence Layer takes care of this. It defines a set of contractual (abstracted) objects which concrete implementations of the components (most especially from their own individual data layers) can implement (and even extend).</s>
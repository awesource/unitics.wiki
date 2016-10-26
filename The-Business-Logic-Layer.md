The business logic layer is the first layer in the design pattern architecture and acts as the base (low-level) component of the entire system.

Key Points
---
* There are two major components of this layer:
  - [The Core Component](https://github.com/awesource/unitics/wiki/%5BBLL%5D-The-Core-Component)
  - The Modules Component
* The Core Component can be seen as the _App Framework_, it controls how the modular parts of the layer inter operates among themselves
* The Modules Component can also be referred as _The Plugin Components_. Functionalities and business requirements are and must be implemented as modules.
* The Modules Component is subdivided into three parts:
  - The Capsules
  - The ModuleInterface
  - The Internal
* The Capsules part of the modules component contains the actual business requirement implementation of individual actions that will be performed by the module
The major functions of the core are:
- [Routing requests to modules](#routing-requests-to-modules)
- Event Handling
- Provides Helper Libraries
- Module Management
- Logging
- Shared data store?

####Routing Requests to Modules
The de-coupling approach taken in this project requires that the app be made up of modules, and that the modules be independent units. This means that a module can also have its own data store. One consequence of this is that there is no *central* database holding all the information needed in the system, instead different modules hold different pieces of information. This also implies that a module may need to request information from another module.

This inter-module communication will be handled by an internal dispatch system.
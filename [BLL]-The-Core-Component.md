The major functions of the core are:
- [Routing requests to modules](#routing-requests-to-modules)
- Event Handling
- Provides Helper Libraries
- Module Management
- Logging
- Shared data store?

####Routing Requests to Modules
The de-coupling approach taken in this project requires that the app be made up of modules, and that the modules be independent units. This means that a module can also have its own data store. One consequence of this is that there is no *central* database holding all the information needed in the system; instead different modules hold different pieces of information. This also implies that a module may need to request information from another module.

This inter-module communication will be handled by an internal dispatch system.

The (over-simplified) workflow is:
* *Module A* a sends a request to the dispatch system holding all the pieces of information describing the action *Module A* wants *Module B* to perform.
* The dispatch system inspects the request to decide whether to route it to the appropriate handler or reject it.
* If all is well the dispatch *allows* the request to get to the appropriate *Module B*.
* *Module B* sends an appropriate response to the dispatcher which in turn sends the response back to *Module A*.
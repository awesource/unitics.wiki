The major functions of the core are:
- [Intent Processor](#intent-processor)
- [Event Handling](#event-handling)
- [Resources](#resources)
- [Helper Libraries](#helper-libraries)
- Module Management
- [Logging](#logging)

####Intent Processor
The de-coupling approach taken in this project requires that the app be made up of modules, and that the modules be independent units. This means that a module can also have its own data store. One consequence of this is that there is no *central* database holding all the information needed in the system; instead different modules hold different pieces of information. This also implies that a module may need to request information from another module. That request is contained in a intent. Every intent sent passes through the intent processor.

####Event Handling
Webhook.

####Resources
Things that can be requested for, perhaps through dependency injection or as singletons. In other words, things that are available globally through service containers.

####Helper Libraries
Collection of optional packages that helps to simplify some tasks.

####Logging
Handles logging.
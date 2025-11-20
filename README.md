# thoughts-on-pluging-based-system

* Plugin registry, including remote
* Composed registry of entities
* Prisma-like repository for cruds, including to get related entities and sefine fields that need to be queried
* Ability to add code hooks
* Ability to add related entities (connect new reposotories or repository-like entities to main entity) on create and update
* Ability to subcribe to events and to publish events
* Check if entiti or entities used somewhere in sustem (co change/delete it)
* Dependencies between entities, circular dependencies forbidden
* Pass methods/repositories only if such dependencies defined
* Narrowed file storage
* Getting api to connect to external services by connections defined separately
* Should we give abliity to define read-only circular dependencies?
* Migrations applied one by one
* Versions in plugin dependencies by explicit versions defined, not by range
* Ability fo forbud all crud operations or writre operations for all entities of for selected entities
* Predefined prompts to generate systems for different use cases, including tests

Plugins has:
* Translation keys
* Permissions
* Rls rules for plugins entities
* Defining required rules for methos
* Permissions for indivilual fields
* Ability to expose handlers through api
* Ability to define tests for user defined methods, mocks for dependencies, maybe even sets of mocks
* Abuilty to define auditing and metrics for handlers

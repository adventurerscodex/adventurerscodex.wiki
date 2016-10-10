# Migrations Description

In order for Adventurer's Codex to continue development without a material disruption of service, 
it is necessary to ensure that current database state is compatible with future code changes.
As such, any code change related to the following will require a migration:

* Removing a field from a database table
* Changing the value of a field
* Renaming a field in the database

**Note**: that adding a new field to the database will not require a migration
as this be handled by a knockout.js mapping.

In order to achieve migrations, before the knockout data is loaded, the migration process
is initiated within the Persitence Service.  

A high-level process is outlined below:

* Invoke the Persistence Service Migration method from init.js
* Determine the application version of the app (settings.js)
* Loop through the migrations in migrations.js
* Determine which migrations should be applied (by comparing current version against application version)
* Loop through each required migration
* Apply the migrations to the datastore

**Note**: If any migration fails, all data is rolled back to the last successful migration, and no further migration will be applied.

# Performing a Migration

A migration requires performing the following:

* Add a new migration file to the migrations folder
* Add the src to the migration file in index.html
* Add a new migration object to the migration file
* Add the migration object name to the list of current migrations in migrations.js

## Migration File

The name of the migration file must follow the following convention:

versionNumber_countOfMigration_affectedmodule

Example: `110_1_skills`

Clarification countOfMigration is required because more than one migration
may occur within a particular version

## Migration Object

A migration object is comprised of the following:

* variable naming convention is the same as file naming convention, but prepend migration_ in front
* the object should contain an attribute entitled `name` (human readable name)
* the object should contain an attribute entitled `version` (i.e. 1.1.0)
* the object should contain an attribute entitled `migration` (a function)
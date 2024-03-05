The codebase has coupled pieces when it comes to the model. Unfortunately, these is no apparent enforcement of the coupling when a database change takes place.

## Impact Level of a Model Change
Model changes affect the codebase in the following modules:
* Model - Located in `app/` - Deals with attribute accessibility.
    * Getters - Access the field in a specified format. Ex: Return a comma separated string as an array of strings.
    * Setters - Set the field in the database in a specified format. Ex: Save an array of strings as a comma separated string.
    * Relationships - Which fields are related to other models (or self). And how this model is related to other models (inverse)
    * Queryable - Specifies whether the field can be queried on. Current supported operations are filterable and selectable.
* Migration - Located in `database/migrations` - Apply the schema change to the database
* IDE Helper - Dev dependency in [`composer.json`](https://github.com/indianracingcommunity/RLIProject/blob/master/composer.json#L105-L108) - Loads the intellisense, which identifies the schema changes in autocomplete.
* Factory - Located in `database/factories` - Used to construct fake models, which are used in testing
* Seeds - Located in `database/seeds` - Used to construct fake worlds (or modules), which are used for creating a test database or for integration testing
* Views / Controller
     * Used in presentation layer in `resources/views`
     * Used in application logic in `app/`

## Points to Consider when making changes
* If modifying a field, ensure that all the current references to the field support both the old and the new version of the field. Phase out support to the older version of the field, in a future commit. DO NOT BREAK THE CODEBASE WITH A MIGRATION CHANGE.
* If deleting a fields, ensure that there are no breaking indices and test cases as a result of the migration.
* If adding a field, ensure that it is accounted for in the factory & seeds, along with the suitable properties in the model.
> Be sure to run `composer run-script post-install-cmd` after the migration to load the changes to the intellisense.

## Note!
* Before committing the change, ensure both the <b>migration</b> (`php artisan migrate`) and <b>rollback</b> (`php artisan migrate:rollback`) work, and are thoroughly tested (with various cycles) before committing.


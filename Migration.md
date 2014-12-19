In the course of developing Omeka you'll probably find reason to modify the data model. Whether you add or remove an entity, or add, remove, or modify a column, you'll need to reflect these changes in the database.

First you need to get the SQL necessary to update an existing, installed database:

`$ ./vendor/bin/doctrine orm:schema-tool:update --dump-sql`

Copy the resulting statements. Then you need to make a migration for the changes:

`$ ant create-migration`

This will prompt you to name the migration. Do so and press enter. Once the task is finished, open the newly created migration file in data/migration/ (it's now prefixed with a datestamp) and use the provided connection object to make whatever changes need to be made, using the SQL you copied previously.

Then you need to update the installation schema:

`$ ant create-schema`

This will overwrite the existing installation schema with the most updated version of the data model.

In order for Omeka to detect a new migration, you'll need to update the Omeka version number. Open Application/Module.php and increment the `VERSION` constant.

Now stage and commit the resulting changes.

`$ git add data/migration/000000000000_MyMigration.php data/install/schema.sql [+ any changed entities]`

`$ git commit`
## Open Eligibility
By default, Ohana API supports the [Open Eligibility](http://openeligibility.org) taxonomy, which is defined in [XML format](https://github.com/auntbertha/openeligibility).

The way we imported the OE taxonomy was to convert the XML to [JSON](https://github.com/codeforamerica/ohana-api/blob/master/data/oe.json), and then parsed this JSON and imported the taxonomy into the database using the [ancestry](https://github.com/stefankroes/ancestry) gem and [this script](https://github.com/codeforamerica/ohana-api/blob/master/lib/tasks/oe.rake).

## Importing your own taxonomy
If you want to use your own taxonomy, one way to do it would be to define it in a CSV file, and import it from there into Ohana. A pull request is in progress for [importing a taxonomy from a CSV file](https://github.com/codeforamerica/ohana-api/pull/288). Basically, you would have columns for the name of the category, its unique taxonomy_id, and the taxonomy_id of its parent if it’s a child of another category.

## Adding new categories to Open Eligibility's taxonomy
If you want to add new categories to the OE taxonomy, you can write a script similar to the ones mentioned above, or just add them one by one in the Rails console using the commands provided by the ancestry gem. Read the gem’s documentation for more details.
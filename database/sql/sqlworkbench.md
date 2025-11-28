# sqlworkbench

[SQL Workbench/J](https://www.sql-workbench.eu/) is a DBMS-independent, cross-platform SQL query tool.
Its main focus is on running SQL scripts (either interactively or as a batch) and export/import features.

It has some nice features and is [quite well documented](https://www.sql-workbench.eu/manual/workbench-manual.html).

## Create DELETE script

Sometimes you need to delete multiple tables in the correct order, so you won't get any foreign key error.

For this you could use SQLWorbench, see also [WbGenerateDelete](https://www.sql-workbench.eu/manual/script-generation.html#command-gendelete)
```sql
-- @WbTag write all tables in correct order of their deletion in script file out_delete_list.sql
--   see https://www.sql-workbench.eu/manual/script-generation.html#command-gendelete
WbGenerateDelete -table="mawi.*" -outputFile=out_delete_list.sql
```

## Configuration

### MS SQL

I have had some smaller issues with MS SQL and SQLWorkbench. Mostly it's about connecting to the correct database and schema.

To connect to the correct database, you should provide the database name in the JDBC URL and also in extended properties:

![sqlworkbench Connection Extended Properties](sqlworkbench_connection_mssql.png "sqlworkbench Connection Extended Properties")

These are my personal notes and tips for using the Entity Framework. Feel free to use and/or share them.

For more information, see the [Official Entity Framework site](http://msdn.microsoft.com/en-us/data/aa937723).

## Push `Model` changes to the database

First, enable Migrations for the project. From the Package Manager Console:

```powershell
Enable-Migrations

# I recommend generating an initial migration before updating the Model
Add-Migration <name>
```

_name_ can be anything. I suggest something like "Initial". After making changes to the Model classes:

```powershell
# Generate a migration
Add-Migration <name>

# Run pending migrations against the database
Update-Database
```

**More information:**

* [Entity Framework > Getting Started > Code First Migrations](http://msdn.microsoft.com/en-us/data/jj591621)

## Programmatically update database changes

If you want your code to automatically update the database (instead of manually running `Update-Database`):

1. Create migrations (see above)
2. Add the following code before the `DbContext` is first referenced. (e.g. in the constructor)

```cs
Database.SetInitializer(new MigrateDatabaseToLatestVersion<DbContext, Configuration>());
```

where _DbContext_ is your data context and _Configuration_ is the `Configuration` class generated during the creation of the first migration.

**References:**

* [Automatically Upgrading on Application Startup (MigrateDatabaseToLatestVersion Initializer)](http://msdn.microsoft.com/en-us/data/jj591621#initializer)
* [How to update-database Programmatically in EntityFramework Codefirst?](http://stackoverflow.com/q/13342516/1058872)
* [Automatic Code First Migrations](http://msdn.microsoft.com/en-us/data/JJ554735.aspx)

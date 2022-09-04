# Package Manager Console  

The Package Manager Console is where you enter commands to do _**migrations**_. When you develop a new application, your data model changes frequently, and each time the model changes, it gets out of sync with the database. You have configured the Entity Framework to automatically drop and re-create the database each time you change the data model. When you add, remove, or change entity classes or change your DbContext class, the next time you run the application it automatically deletes your existing database, creates a new one that matches the model, and seeds it with test data.

This method of keeping the database in sync with the data model works well until you deploy the application to production. When the application is running in production, it is usually storing data that you want to keep, and you don't want to lose everything each time you make a change such as adding a new column. The Code First Migrations feature solves this problem by enabling Code First to update the database schema instead of dropping and re-creating the database.

**See the below screenshot to see how to open the Package Manager Console.**

![Open Migrations Tool](https://github.com/jims6602/ImageForWiki/blob/main/AutomatedTellerMachine/OpenMigrationsTool.png)

**Package Manager Console.**

![Package Manager Console](https://github.com/jims6602/ImageForWiki/blob/main/AutomatedTellerMachine/PackageManagerConsole.png)

# Example Migrations Commands

Each package is licensed to you by its owner. NuGet is not responsible for, nor does it grant any licenses to, third-party packages. Some packages may include dependencies which are governed by additional licenses. Follow the package source (feed) URL to determine any dependencies.

Package Manager Console Host Version 3.4.4.1321

Type 'get-help NuGet' to see all available NuGet commands.

_**PM> Enable-Migrations -ContextType ApplicationDbContext**_  

Checking if the context targets an existing database...  
Detected database created with a database initializer. Scaffolded migration '201801181825589_InitialCreate' corresponding to existing database. To use an automatic migration instead, delete the Migrations folder and re-run Enable-Migrations specifying the -EnableAutomaticMigrations parameter.  
Code First Migrations enabled for project AutomatedTellerMachine.  

_**PM> Add-Migration AccountNumberChanges**_  

Scaffolding migration 'AccountNumberChanges'.  
The Designer Code for this migration file includes a snapshot of your current Code First model. This snapshot is used to calculate the changes to your model when you scaffold the next migration. If you make additional changes to your model that you want to include in this migration, then you can re-scaffold it by running 'Add-Migration AccountNumberChanges' again.  

_**PM> Update-Database**_  

Specify the '-Verbose' flag to view the SQL statements being applied to the target database.  
Applying explicit migrations: [201801191730285_AccountNumberChanges].  
Applying explicit migration: 201801191730285_AccountNumberChanges.  
Running Seed method.  

_**PM> Update-Database**_    

Specify the '-Verbose' flag to view the SQL statements being applied to the target database.  
No pending explicit migrations.  
Applying automatic migration: 201801191948041_AutomaticMigration.  

Automatic migration was not applied because it would result in data loss. Set AutomaticMigrationDataLossAllowed to 'true' on your DbMigrationsConfiguration to allow application of automatic migrations even if they might cause data loss. Alternately, use Update-Database with the '-Force' option, or scaffold an explicit migration.  

_**PM> Update-Database -Force**_

Specify the '-Verbose' flag to view the SQL statements being applied to the target database.  
No pending explicit migrations.  
Applying automatic migration: 201801191949337_AutomaticMigration.  
Running Seed method.  

# Migration Folder  

The _**Configuration**_ file is when you put the seed code for populating the database with values.

![Migration Folder](https://github.com/jims6602/ImageForWiki/blob/main/AutomatedTellerMachine/MigrationsFolder.png)

# Set up the Seed Method  

When you are dropping and re-creating the database for every data model change, you use the initializer class's Seed method to insert test data, because after every model change the database is dropped and all the test data is lost. With Code First Migrations, test data is retained after database changes, so including test data in the Seed method is typically not necessary. In fact, you don't want the Seed method to insert test data if you'll be using Migrations to deploy the database to production because the Seed method will run in production. In that case, you want the Seed method to insert into the database only the data that you need in production. For example, you might want the database to include actual department names in the Department table when the application becomes available in production.

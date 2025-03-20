## Overview

All APIs that support the My AmeriCorps Portal follow a consistent structure. This structure consists of

* API project
* Unit Tests project
* Entity Framework Migrations project
* Database Updater project

## Pre-Requisites

The APIs are backed by a Postgres database. Postgres can be downloaded from [here](https://www.postgresql.org/download/).
In addition to this, make sure to have [.NET 8](https://dotnet.microsoft.com/en-us/download/dotnet/8.0) and [EF tools](https://learn.microsoft.com/en-us/ef/core/cli/dotnet#installing-the-tools). This is required to run EF migrations.

### Configuration File
By default, the application will load the database connection string from Azure Key Vault. The checked in configuration file does not contain the Key Vault secret for security reasons, hence running the code as is will not be able to connect to a database. 

The API projects load an optional file `appsettings.local.json` and the values in this file override all other values. This means, if you want to connect to your local database, manually create a `appsettings.local.json` file (this file is in `.gitignore`, make sure to keep it outside of source control). To connect to your local database, the `appsettings.local.json` file should look something like this:

```json
{
  "ListingsContextOptions": {
    "DefaultConnectionString2": "Your Local Connection String"
  }
}

```

In this case, `ListingsContextOptions` refers to the name of the DTO used in with `IOptions` pattern. Replace that name by the appropriate name of the API you are working on.

### Setting up Your Local Database

Setup your local connection string in `appsettings.local.json` file in the `AmeriCoeps.ApuName.Data.Migrations` project, and then, in the command line run

`dotnet ef database update`

This will apply all existing EF migrations to your local database.

## Running the Project

On the `AmeriCorps.ApiName.Api` project, either:

 * Setup the connection string to your local database in the `appsettings.local.json` file, or
 * Add the client secret to connect to the dev Azure Key Vault and connect to the dev database as a user secret. See [this](https://learn.microsoft.com/en-us/aspnet/core/security/app-secrets?view=aspnetcore-8.0&tabs=windows#enable-secret-storage) to add a settings as a user secret. The `secrets.json` file will look something like this:

```json
{
  "KeyVaultOptions": {
    "ClientSecret": "Key Vault Client Secret"
  }
}
```

Once this database connection is set up, launch the API project.
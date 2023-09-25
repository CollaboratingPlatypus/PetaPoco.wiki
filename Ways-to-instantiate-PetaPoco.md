There are a few various ways to construct a new instance of PetaPoco, each solving a particular use case.

The API, as it stands, comprises:

```cs
// Fluent configuration constructor
public Database(IBuildConfiguration configuration)

// Traditional constructors
public Database(IDbConnection connection, IMapper defaultMapper = null)
public Database(string connectionString, string providerName, IMapper defaultMapper = null)
public Database<TDatabaseProvide>(string connectionString, IMapper defaultMapper = null)
public Database(string connectionString, DbProviderFactory factory, IMapper defaultMapper = null)
public Database(string connectionString, IProvider provider, IMapper defaultMapper = null)
```

If you're using Full Framework (4.x) where the `ConfigurationManager` class is available, these additional constructors are available:

```cs
// Traditional constructors for framework 4.x
public Database(IMapper defaultMapper = null)
public Database(string connectionStringName, IMapper defaultMapper = null)
```


## General information

Version 5.1.84 or greater does not require a [DbProviderFactory](https://learn.microsoft.com/en-us/dotnet/framework/data/adonet/obtaining-a-dbproviderfactory) registration for any particular SQL client. However, there is potential for a minor gotcha here, as the provider name still needs to be set as PetaPoco uses this to choose correct DB provider. A list of valid provider names is given below.

_**Note:** Users of the T4 templates will still require a DbProviderFactory registration, a valid .net provider name and the additional GAC registration of their selected SQL client. For more detailed instructions for the T4 template usage, please read the top of the [T4 include file](https://github.com/CollaboratingPlatypus/PetaPoco/blob/master/T4Templates/PetaPoco.Core.ttinclude)._

## Fluent configuration constructor

#### `public Database(IBuildConfiguration configuration)`

PetaPoco supports [fluent configuration](Fluent-Configuration) and is the easiest way to configure and create PetaPoco instances. Please read the [documentation](Fluent-Configuration) for more information.

## Traditional constructors

#### `public Database(IDbConnection connection, IMapper defaultMapper = null)`

The constructor which takes an instance of an [existing connection](https://learn.microsoft.com/en-us/dotnet/api/system.data.idbconnection) is one of PetaPoco's more interesting and less known features. The **why** lies with the use case. It's not hard to imagine a situation where a project uses its own implementation of a DAL or a product like [EF](https://learn.microsoft.com/en-us/aspnet/entity-framework) and has a need to easily access/manipulate data. In such a case, one can simply acquire a IDbConnection and construct an instance of PetaPoco for easy data access and manipulation.

_**Note:** Please be aware that PetaPoco does not take ownership of the connection management when using this constructor, that responsibility is left to the caller._
 
***

#### `public Database(string connectionString, string providerName, IMapper defaultMapper = null)`

With this constructor one simply provides a connection string and a provider name. A table of valid provider names can be found [here](Connection-string-provider-names#provider-names).

***

#### `public Database<TDatabaseProvider>(string connectionString, IMapper defaultMapper = null)`

The same as the previous constructor, except that you can write `new Database<SqlServerDatabaseProvider>("myConnString")`, which helps you with Intellisense, instead of `new Database("myConfigString", "SqlServerDatabaseProvider")` 

***

#### `public Database(string connectionString, DbProviderFactory factory, IMapper defaultMapper = null)`

***

#### `public Database(string connectionString, IProvider provider, IMapper defaultMapper = null)`

This constructor is one of the more flexible when compared with others. The flexibility is due to the acceptance of a provider and optional default mapper. The IProvider is the interface that all built-in DB providers inherit. This means that using this constructor, one can provide their own DB provider, perhaps supporting an unsupported DB type, or their own customised DB type by extending one of the built-in providers. Or simply, to have absolute control. 

> Sample instantiation of firebird DB.

```C#
var connectionString = ConfigurationManager.ConnectionStrings["firebird"].ConnectionString;
var db = new Database(connectionString, new FirebirdDBPovider());
```

> Sample custom SQL Server DB Provider

```C#
public class CustomSqlServerDatabaseProvider : SqlServerDatabaseProvider
{
    public override string GetExistsSql()
    {
        return base.GetExistsSql() + "/*PetaWasEre2015/*";
    }
}

var connectionString = ConfigurationManager.ConnectionStrings[0].ConnectionString;
var db = new Database(connectionString, new CustomSqlServerDatabaseProvider());
```

## Additional traditional constructors for framework 4.x

#### `public Database(IMapper defaultMapper = null)`

The parameterless constructor is a quick and easy way to create a new instance of PetaPoco. This constructor will use the first [connection string](https://learn.microsoft.com/en-us/dotnet/framework/data/adonet/connection-strings-and-configuration-files) it finds in the app/web configuration.

> Sample postgre app/web configuration file.

```xml
<?xml version="1.0" encoding="utf-8"?>
<configuration>
  <connectionStrings>
    <add name="postgres" connectionString="Host=127.0.0.1;Username=petapoco;Password=petapoco;Database=petapoco;Port=5001;" providerName="Npgsql"/>
  </connectionStrings>
</configuration>
```

**Note:** If you have a machine.config file (as most developers' machines do), that file is read _before_ app.config, so that this constructor may not give the results you expect. If you want your project to always ignore connection strings in machine.config and just use the ones in app.config, then add a `<clear />` element in app.config before your first connection string:

```xml
<configuration>
  <connectionStrings>
    <clear />
    <add name=etc. />
  </connectionStrings>
</configuration>
```

***

#### `public Database(string connectionStringName, IMapper defaultMapper = null)`

Hopefully, this one is fairly obvious. If you guessed it maps the given connection string name to a connection string in the app/web config with the same name, then congrats for you. 

_**Note:** Ensure you give the connection string entry a valid provider name. A table of valid provider names can be found [here](Connection-string-provider-names#provider-names). If no provider name is set, the default SQL Server provider is used._

> Sample MySQL app/web configuration file.

```XML
<?xml version="1.0" encoding="utf-8"?>
<configuration>
    <connectionStrings>
        <add name="mysql" connectionString="Server=127.0.0.1;Uid=petapoco;Pwd=petapoco;Database=petapoco;Port=5002" providerName="MySql" />        
    </connectionStrings>
</configuration>
```

> Sample instantiation of PetaPoco using the aforementioned MySQL configuration.

```C#
var db = new Database("mysql");
```

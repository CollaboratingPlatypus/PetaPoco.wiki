There are various way to construct a new instance of PetaPoco, each solving a particular use case.

The API, as it stands, comprises:

```c#
// Fluent configuration constructor
public Database(IBuildConfiguration configuration)

// Traditional constructors
public Database()
public Database(IDbConnection connection)
public Database(string connectionString, string providerName = null)
public Database(string connectionString, DbProviderFactory factory)
public Database(string connectionStringName)
public Database(string connectionString, IProvider provider, IMapper defaultMapper = null)
```

## General information

Version 5.1.84 or greater does not require a [DbProviderFactory](https://msdn.microsoft.com/en-us/library/dd0w4a2z.aspx) registration for any particular SQL client. However, there is potential for a minor gotcha here, as the provider name still needs to be set as PetaPoco uses this to choose correct DB provider. A list of valid provider names is given below. 

_**Note:** Users of the T4 templates will still require a DbProviderFactory registration, a valid .net provider name and the additional GAC registration of their selected SQL client. For more detailed instructions for the T4 template usage, please read the top of the [T4 include file](https://github.com/CollaboratingPlatypus/PetaPoco/blob/master/PetaPoco/T4%20Templates/PetaPoco.Core.ttinclude)._

## Fluent configuration constructor

#### `public Database(IBuildConfiguration configuration)`

PetaPoco supports [fluent configuration](Fluent-Configuration) and is the easiest way to configure and create PetaPoco instances. Please read the [documentation](Fluent-Configuration) for more information.

## Traditional constructors

#### `public Database()`

The parameterless constructor is a quick and easy way to create a new instance of PetaPoco. This constructor will use the first [connection string](https://msdn.microsoft.com/en-us/library/ms254494.aspx) it finds in the app/web configuration.

> Sample postgre app/web configuration file.

```xml
<?xml version="1.0" encoding="utf-8"?>
<configuration>
  <connectionStrings>
    <add name="postgres" connectionString="Host=127.0.0.1;Username=petapoco;Password=petapoco;Database=petapoco;Port=5001;" providerName="Npgsql"/>
  </connectionStrings>
</configuration>
```

***

#### `public Database(IDbConnection connection)`

The constructor which takes an instance of an [existing connection](https://msdn.microsoft.com/en-us/library/system.data.idbconnection.aspx) is one of PetaPoco's more interesting and less known features. The **why** lies with the use case. It's not hard to imagine a situation where a project uses its own implementation of a DAL or a product like [EF](http://www.asp.net/entity-framework) and has a need to easily access/manipulate data. In such a case, one can simply acquire a IDbConnection and construct an instance of PetaPoco for easy data access and manipulation.

_**Note:** Please be aware that PetaPoco does not take ownership of the connection management when using this constructor, that responsibility to left to the caller._
 
***

#### `public Database(string connectionString, string providerName = null)`

With this constructor one simply provides a connection string and an optional provider name. If no provider name is given, the default SQL Server provider is used. A table of valid provider names can be found [here](#valid-provider-names).

***

#### `public Database(string connectionStringName)`

Hopefully this one is fairly obvious. If you guessed it maps the given connection string name to a connection string in the app/web config with the same name, then congrats for you. 

_**Note:** Ensure you give the connection string entry a valid provider name. A table of valid provider names can be found [here](#valid-provider-names). If no provider name is set, the default SQL Server provider is used._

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

***

#### `public Database(string connectionString, IProvider provider, IMapper defaultMapper = null)`

This constructor is the one of the more flexible when compared with the others. The flexibility is due to acceptance of a a provider and optional default mapper. The IProvider is the interface that all built-in DB providers inherit. This means that using this constructor, one can provide their own DB provider, perhaps supporting an unsupported DB type, or their own customised DB type by extending one of the built-in providers. Or simply, to have absolute control. 

> Sample instantiation of firebird DB. (See [#210](/CollaboratingPlatypus/PetaPoco/issues/210), if you're interested developing it)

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

## Provider names

Valid provider names are:

|Provider|Accepted provider names|Other|
---------|-----------------------|-----|
|SqlServerDatabaseProvider|SqlServer, System.Data.SqlClient|Is the default|
|MySqlDatabaseProvider|MySql, MySql.Data.MySqlClient||
|PostgreSQLDatabaseProvider|Npgsql, pgsql||
|SQLiteDatabaseProvider|SQLite, System.Data.SQLite||
|SqlServerCEDatabaseProviders|SqlServerCe, SqlCeConnection, System.Data.SqlServerCe.4.0||
|OracleDatabaseProvider|Oracle, Oracle.ManagedDataAccess.Client||
|MsAccessDbDatabaseProvider|OLEDB|Connection string must have either Microsoft.ACE.OLEDB.12.0 or Microsoft.Jet.OLEDB.4.0|
|FirebirdDbDatabaseProvider|Firebird, FbConnection|**beta**|



> Sample provider name in use.

```xml
<?xml version="1.0" encoding="utf-8"?>
<configuration>
  <connectionStrings>
    <add name="SomeName" connectionString="SomeConnectionString" providerName="Npgsql"/>
  </connectionStrings>
</configuration>
```

_**Note:** the casing of the provider name does not matter._
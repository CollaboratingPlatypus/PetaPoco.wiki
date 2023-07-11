Mapping Pocos (aka Models/Entities), in our opinion, is super simple. However, as there's a lot of flexibility built-in, it might seem a little confusing to begin with. Please don't confuse complexity with flexibility. Because different methods of mapping suit different situations it's unlikely you'll use everything. Pick what works for you and the project. In many cases, simple turn-key convention mapping will work.

> **Note:** The Standard mapper has been replaced with the newer Convention mapper, with regression tests in-place. The Convention mapper offers more flexibility in customizing the mapper's functionality, without having to "roll your own" using inheritance. While the Standard mapper will continue to be shipped and supported, we suggest that you try out the newer Convention mapper, as it may simplify your existing implementation.

A few common questions:

* Do I have to use attributes? **No**
* Can I use my own attributes? **Yes** (possible with either a custom mapper or an altered convention mapper)
* Can I register mappers per type/assembly? **Yes**
* Can I have different default mappers for each PetaPoco instance? **Yes** (however, note that mappers registered using the static `Mapper` methods are global)
* Can I remove/unregister a mapper by type/assembly? **Yes**

## Convention Mapper

The convention mapper carries over the conventions used by the standard mapper, but is also configurable. Having an easily configurable convention mapper fits nicely with [fluent configuration](Fluent-Configuration). For example, the convention mapper makes altering the convention for PostgreSQL very simple, or customizing the naming convention for the table and column names, as shown below:

```cs
.UsingDefaultMapper<ConventionMapper>(m =>
{
    // OrderLine => order_lines
    m.InflectTableName = (inflector, tbl) => inflector.Pluralise(inflector.Underscore(tbl));
    // OrderLineId => order_line_id
    m.InflectColumnName = (inflector, col) => inflector.Underscore(col);
})
```

### Default Convention

#### Table Mapping Convention

PetaPoco uses the following process when [mapping tables](https://github.com/CollaboratingPlatypus/PetaPoco/blob/master/PetaPoco/Core/TableInfo.cs):

1. The convention mapper first checks if the class is decorated with `TableNameAttribute` to obtain the table name. If not found, the `Type.Name` for the class and is passed through the `InflectTableName` hook (which by convention does nothing), and used as the database table name.
2. The mapper then checks if the class is decorated with `PrimaryKeyAttribute`. If found, the attribute's properties are used to determine the primary key column name, auto-increment flag, and (if Oracle) an optional sequence name. If found, table mapping ends here.
3. If not found, it attempts to find the first property in that class that fits the naming format `"Id"`, `"{Type.Name}Id"`, or `"{Type.Name}_Id"`, case-insensitive. If no property is found, the table is treated as one without a primary key, and table mapping ends here.
3. If a property fitting this naming convention is found, the `PropertyInfo.Name` for that property is passed through the `InflectColumnName` hook (which by convention does nothing), and used as the primary key column name.
4. The property is then passed through `IsPrimaryKeyAutoIncrement` to determine whether the column is auto-incrementing. By convention, it will be true if the `PropertyInfo.PropertyType` is of type `long`, `ulong`, `int`, `uint`, `short`, or `ushort`.
5. Finally, the property is passed through the `GetSequenceName` hook (which by convention does nothing).

Pseudocode for MapTable:

```rust
Does class type have a TableNameAttribute?
    Yes: table name = TableNameAttribute.Value
    No:  table name = call.InflectTableName(Type.Name)
Continue

Does class type have a PrimaryKeyAttribute?
    Yes:
        primary key = PrimaryKeyAttribute.Value
        auto increment = PrimaryKeyAttribute.AutoIncrement
        sequence name = PrimaryKeyAttribute.SequenceName
    No:
        Does any property match "Id", "{Type.Name}Id" or "{Type.Name}_Id"?
            Yes:
                primary key = call.InflectColumnName(PropertyInfo.Name)
                auto increment = call.IsPrimaryKeyAutoIncrement(PropertyInfo.PropertyType)
                sequence name = call.GetSequenceName(Type, PropertyInfo)
            No:
                no primary key
```

Pseudocode for IsPrimaryKeyAutoIncrement:

```rust
Is property type `long`, `ulong`, `int`, `uint`, `short`, or `ushort`?
    Yes: primary key is auto-increment
    No:  primary key is not auto-increment
```

#### Map column convention

When mapping the [column info](https://github.com/CollaboratingPlatypus/PetaPoco/blob/master/PetaPoco/Core/ColumnInfo.cs), the convention mapper will first check if the parent class is decorated with the `ExplicitColumnsAttribute`. If the parent is decorated, it will then require the current property to be decorated with either the `ColumnAttribute` or `ResultColumnAttribute`, else no mapping is produced. Then the mapper will check if the current property is decorated with the `IgnoreAttribute`, which when found will not produce a mapping. The mapper will next map the column name by checking for the `ColumnAttribute` or `ResultColumnAttribute` value, if decorated and set, else the `PropertyInfo.Name` with the value being passed through the `InflectColumnName` hook (by convention does nothing) will be used. Where the property was decorated with the `ResultColumnAttribute`, the `ColumnInfo.ResultColumn` property will be flagged.

Pseudo code - map column

```
    Does parent have ExplicitColumnsAttribute?
        Does property not have either ColumnAttribute or ResultColumnAttribute?
            End = Do not map
        Continue
    Continue

    Does property have IgnoreAttribute?
        End = Do not map
    Continue

    Does property have ColumnAttribute or ResultColumnAttribute
        Does the attribute have Name value?
            Column name = Attribute.Name
        Else
            Column name = call.InflectColumnName(PropertyInfo.Name)
        Continue

        Is attribute a ResultColumnAttribute?
             Result column = true
    Else
        Column name = call.InflectColumnName(PropertyInfo.Name)
```

Pseudo code - Inflect column name
```
    Does nothing
```

## Mapping attributes

**TableName**

Is an attribute, which when applied to a Poco class, specifies the DB table name which it maps to.

**PrimaryKey**

Is an attribute, which when applied to a Poco class, specifies the primary key column. Additionally, specifies whether the column is auto incrementing and the optional sequence name for Oracle sequence columns.

**ExplicitColumns**

Is an attribute which, when applied to a Poco class, states all columns must be explicitly mapped using either the Column or ResultColumn attribute.

**Column**

Is an attribute which can decorate a Poco property to mark the property as a column. It may also optionally supply the DB column name. 

_Note: when no column name is supplied and the Convention mapper is being used, the property name is passed through the `InflectColumnName` hook._

**ResultColumn**

Is an attribute which can decorate a Poco property as a result only column. A result only column is a column that is only populated in queries and is not used for updates or inserts operations.

_Note: By default, ResultColumns are not included in auto-generated SQL. To read a ResultColumn from the database, you must either specify `IncludeInAutoSelect.Yes` when applying the attribute, or build the `SELECT` statement yourself and specify the columns you want._

**Ignore**

Is an attribute which can decorate a Poco property to ensure PetaPoco does not map column and therefore ignores the column.

## Global mapper registrations

The global `Mappers` class is a static helper class which is used to register mappings in a global manner. Any global registered mapping overrides a PetaPoco's instance default mapper (See below [Default mapper per PetaPoco instance
](Mapping-Pocos#default-mapper-per-petapoco-instance).

The mapper class API, as it stands is:

``` c#
    public static class Mappers
    {
        public static void Register(Assembly assembly, IMapper mapper)
        public static void Register(Type type, IMapper mapper)
    
        public static void Revoke(Assembly assembly)
        public static void Revoke(Type type)
        public static void Revoke(IMapper mapper)
        public static void RevokeAll()
    }
```

**Register(Assembly assembly, IMapper mapper)** Registers a mapper for all types in a specific assembly.

**Register(Type type, IMapper mapper)** Registers a mapper for a single POCO type.

**Revoke(Assembly assembly)** Remove all mappers for all types in a specific assembly.

**Revoke(Type type)** Remove the mapper for a specific type.

**Revoke(IMapper mapper)** Revoke an instance of a mapper.

**RevokeAll()** Revokes all registered mappers.

## Default mapper per PetaPoco instance

When using the [fluent configuration](Fluent-Configuration) or the [constructor](Ways-to-instantiate-PetaPoco) which accepts an instance of [IMapper](https://github.com/CollaboratingPlatypus/PetaPoco/blob/master/PetaPoco/Core/IMapper.cs), a PetaPoco consumer is able to control the default mapper. Put simply, the default mapper is the mapper which is used when no mapper has been registered for the Poco (See above [Global mapper registrations](Mapping-Pocos#global-mapper-registrations). 

If no default mapper is supplied, the default mapper PetaPoco will use is the Convention mapper (without modification).

## Roll your own mapper

To create your own mapper, you'll need to extend the [IMapper](https://github.com/CollaboratingPlatypus/PetaPoco/blob/master/PetaPoco/Core/IMapper.cs) interface. 

The contract, as it stands:

``` c#
    TableInfo GetTableInfo(Type pocoType);
    ColumnInfo GetColumnInfo(PropertyInfo pocoProperty);
    Func<object, object> GetFromDbConverter(PropertyInfo targetProperty, Type sourceType);
    Func<object, object> GetToDbConverter(PropertyInfo sourceProperty);
```

**GetTableInfo**

For this method, the implementer must a TableInfo object populated using the details for the given Poco type, or null if the mapper cannot map the given Poco type.

**GetColumnInfo**

For this method, the implementer must return a ColumnInfo object populated using the details for the given Poco column or null. A handy tip to get the parent poco's type is `pocoProperty.DeclaringType`. The returning of null means the column is not mapped.

**GetFromDbConverter** and **GetToDbConverter**

For these methods, the implementer may apply any conversions to/from DB types/Poco types. For instance, in Sqlite all numbers are stored as longs. In addition, there's no real support for DateTime, so it can be easier to store the value as a number using the `DateTime.Ticks`. Given that all numbers are stored as longs, a conversion step to and from is required and both the `GetFromDbConverter` and `GetToDbConverter` participate in fulfilling this. If you need to control conversion on a per-field basis, see [ValueConverters](Value-Converters)

Checkout [SqliteDBTestProvider](https://github.com/CollaboratingPlatypus/PetaPoco/blob/master/PetaPoco.Tests.Integration/Databases/Sqlite/SqliteDBTestProvider.cs) as an example. Another good example is the [ConventionMapper](https://github.com/CollaboratingPlatypus/PetaPoco/blob/master/PetaPoco/Core/ConventionMapper.cs)

## Example Pocos/Mappings

``` c#
    public class Note
    {
        public int Id { get; set; }

        public DateTime CreatedOn { get; set; }

        public string Text { get; set; }
    }
```

``` c#
    [ExplicitColumns]
    [TableName("Orders")]
    [PrimaryKey("Id")]
    public class Order
    {
        [Column]
        public int Id { get; set; }

        [Column]
        public Guid PersonId { get; set; }

        [Column]
        public string PoNumber { get; set; }

        [Column]
        public DateTime CreatedOn { get; set; }

        [Column]
        public string CreatedBy { get; set; }

        [Column("OrderStatus")]
    }
```

``` c#
    [TableName("OrderLines")]
    [PrimaryKey("Id")]
    public class OrderLine
    {
        [Column]
        public int Id { get; set; }

        [Column]
        public int OrderId { get; set; }

        [Column(Name = "Qty")]
        public short Quantity { get; set; }

        [Column]
        public decimal SellPrice { get; set; }

        [ResultColumn]
        public decimal Total { get; set; }
    }
```

``` c#
    [TableName("People")]
    [PrimaryKey("Id", AutoIncrement = false)]
    public class Person
    {
        [Column]
        public Guid Id { get; set; }

        [Column(Name = "FullName")]
        public string Name { get; set; }

        [Column]
        public long Age { get; set; }

        [Column]
        public int Height { get; set; }

        [Column]
        public DateTime? Dob { get; set; }

        [Ignore]
        public string NameAndAge => $"{Name} is of {Age}";
    }
```

``` c#
    [TableName("TransactionLogs")]
    public class TransactionLog
    {
        public string Description { get; set; }

        public DateTime CreatedOn { get; set; }
    }
```
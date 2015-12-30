Mapping entities (AKA Models/Pocos) in our opinion is super simple. However, as there's a lot of flexibility built-in, it might seem a little confusing to begin with. Please don't confuse complexity with flexibility, and because different methods of mapping suit different situations it's unlikely you'll use everything. Pick what works for you and the project. Most of on the time, simple turn-key convention mapping will work for you!

_Note: The Standard mapper has been replaced with newer Convention mapper (Regression tests in-place). The primary reason for it's replacement is to support more scenarios and not rely on inheritance to alter its functionality. The Standard mapper will continue to be shipped, however, we suggest a look at the newer convention mapper as it may simplify your existing code._

A few common questions:

* Do I have to use attributes? No
* Can I register mappers per type/assembly? Yes
* Can I remove a registration per type/assembly? Yes
* Can I have different default mappers for PetaPoco instance? Yes (However, mappers registered through `Mappers` are global)
* Can I use my own attributes? Yes (this possible with a custom mapper or altered convention mapper)

## Convention mapper

Convention mapper honours the standard mapper conventions, but the key difference is that the convention is configurable. Having a easily configurable convention mapper fits nicely with [fluent configuration](Fluent-Configuration). For instance, the convention mapper makes altering the convention for PostgreSQL very simple. 

```c#
    .UsingDefaultMapper<ConventionMapper>(m =>
    {
        // produces order_lines
        m.InflectTableName = (inflector, tn) => inflector.Pluralise(inflector.Underscore(tn));

        // produces order_line_id
        m.InflectColumnName = (inflector, cn) => inflector.Underscore(cn);
    })
```

### Convention mapper's default convention

#### Map table convention

To map the table info, the convention mapper will try first to find the `TableNameAttribute` to get the name, else the fallback will be the `Type.Name`, with the `Type.Name` value being passed passed through the `InflectTableName` hook (by convention does nothing). Next the mapper will then look for the `PrimaryKeyAttribute` attribute to get the column name, auto increment flag and optional sequence name. If no `PrimaryKeyAttribute` is found, the fallback is to find the first column fitting the the naming format (casing does not matter) of `Id`, `Type.Name + "Id" or `Type.Name + "_Id". Where a property fitting the naming convention is found, the `PropertyInfo.Name` is passed through the `InflectColumnName` (by convention does nothing) hook and used as the column name. It is then passed through the `IsPrimaryKeyAutoIncrement` to decided if the column an auto increment or not, which by convention will be true if the `PropertyInfo.PropertyType` is any type of long, ulong, int, uint, short or ushort. Lastly the it is then passed through the `GetSequenceName` hook, which by convention does nothing.

Pseudo code - table

```
    Does type have TableNameAttribute?
        Table name = TableNameAttribute.Value
    Else
        Table name = call.InflectTableName(Type.Name)
    
    call.MapPrimaryKey
```

Pseduo code - primary key

```
    Does property have PrimaryKeyAttribute?
        Primary Key = PrimaryKeyAttribute.Value
        Auto Increment = PrimaryKeyAttribute.AutoIncrement
        Sequence Name = PrimaryKeyAttribute.SequenceName
    Else Does any property match "Id", Type.Name + "Id" or Type.Name + "_Id"
        Primary Key = call.InflectTableName(PropertyInfo.Name)             
        Auto Increment = call.IsPrimaryKeyAutoIncrement(PropertyInfo.PropertyType)
        Sequence Name = call.GetSequenceName(Type, PropertyInfo)
    Else
        No primary key
```

Pseduo code - is primary key auto increment

```
    Is property type any of Long, ULong, Int, UInt, Short or UShort
        Yes
    Else
        No
```

Pseduo code - Get sequence name/Inflect table name/Inflect column name
```
    Does nothing
```

#### Map column convention

WIP :fire:

## Mapping attributes

**TableName**

Is an attribute, which when applied to a Poco class, specifies the the DB table name which it maps to.

**PrimaryKey**

Is an attribute which can decorate a poco property as the primary key column. Additionally, specifies whether the column is auto incrementing and the optional sequence name for Oracle sequence columns.

**ExplicitColumns**

Is an attribute which, when applied to a Poco class, states all columns must be explicitly mapped using either a Column or ResultColumn attribute.

**Column**

Is an attribute which can decorate a Poco property to mark the property as a column. It may also optionally supply the DB column name. 

**ResultColumn**

Is an attribute which can decorate a poco property as a result only column. A result only column is a column that is only populated in queries and is not used for updates or inserts operations.

**Ignore**

Is an attribute which can decorate a poco property to ensure PetaPoco does not map but ignores the column.

## Global mapper registrations

WIP :fire:

## Default mapper per PetaPoco instance

WIP :fire:

## Roll your own mapper

To create your own mapper, you'll need to extend the IMapper interface. 

The contract as it stands:

``` c#
    TableInfo GetTableInfo(Type pocoType);
    ColumnInfo GetColumnInfo(PropertyInfo pocoProperty);
    Func<object, object> GetFromDbConverter(PropertyInfo targetProperty, Type sourceType);
    Func<object, object> GetToDbConverter(PropertyInfo sourceProperty);
```

**GetTableInfo**

For this method, you return a TableInfo object populated using the details for the given poco type. Return null if the mapper cannot map the given poco.

**GetColumnInfo**

For this method, you return a ColumnInfo object populated using the details for the given poco column. A handy tip to get the parent poco's type `pocoProperty.DeclaringType`. Return null if the column for the given poco should not be mapped.

**GetFromDbConverter** and **GetToDbConverter**

For these methods, you may apply any conversions to/from DB types/Poco types. For instance, in Sqlite all numbers are stored as longs. In addition, there's no real support for DateTime, and  due to these restriction, it may be easier to store the value as DateTime.Ticks. Given all numbers are stored as longs, a conversion step to and from is required and both the `GetFromDbConverter` and `GetToDbConverter` participate in fulfilling this. Checkout 
[SqliteDBTestProvider](https://github.com/CollaboratingPlatypus/PetaPoco/blob/master/PetaPoco.Tests.Integration/Databases/Sqlite/SqliteDBTestProvider.cs) as an example. Another good example is the [ConventionMapper ](https://github.com/CollaboratingPlatypus/PetaPoco/blob/master/PetaPoco/Core/ConventionMapper.cs)

## Example pocos/mappings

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
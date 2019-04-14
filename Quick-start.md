## Define your entities

```c#
public class Article
{
    public long Id { get; set; }
    public string Title { get; set; }
    public DateTime DateCreated { get; set; }
    public bool Draft { get; set; }
    public string Content { get; set; }
}
```

> For more information about mapping entities, see [mapping entities](/CollaboratingPlatypus/PetaPoco/wiki/Mapping-Pocos)


## Create an instance of PetaPoco

```c#
var db = new PetaPoco.Database("connectionStringName");

// Or the fluent configuration (PostgreSQL as an example)
var db = DatabaseConfiguration.Build()
         .UsingConnectionString("Host=127.0.0.1;Username=petapoco;Password=petapoco;Database=petapoco;Port=5001")
         .UsingProvider<PostgreSQLDatabaseProvider>()
         .UsingDefaultMapper<ConventionMapper>(m =>
         {
             m.InflectTableName = (inflector, s) => inflector.Pluralise(inflector.Underscore(s));
             m.InflectColumnName = (inflector, s) => inflector.Underscore(s);
         })
         .Create();
```

> For more information about instantiating PetaPoco, see [ways to instantiate PetaPoco](/CollaboratingPlatypus/PetaPoco/wiki/Ways-to-instantiate-PetaPoco)

## Save an entity

```c#
var article = new Article { Title = "Our first entry", DateCreated = DateTime.UtcNow(), Content = "Some content..." };

db.Save("Articles", "Id", article);
// With more advanced mapping, you could have called db.Save(article);
```

> For more information about inserting, updating or saving entities, see [inserting](/CollaboratingPlatypus/PetaPoco/wiki/Inserting), [updating](/CollaboratingPlatypus/PetaPoco/wiki/Updating), [deleting](/CollaboratingPlatypus/PetaPoco/wiki/Deleting) and [saving](/CollaboratingPlatypus/PetaPoco/wiki/Saving).

## Query for all articles

```c#
foreach (var a in db.Query<article>("SELECT * FROM Articles"))
{
    Console.WriteLine($"{a.Id} - {a.Title}");
}
```
> For more information about querying, see [querying](/CollaboratingPlatypus/PetaPoco/wiki/Querying)

## Delete the article
```c#

db.Delete("Articles", "Id", article.Id);
// Or db.Delete("Articles", "Id", article);
// With more advanced mapping, you could have called db.Delete(article);
```





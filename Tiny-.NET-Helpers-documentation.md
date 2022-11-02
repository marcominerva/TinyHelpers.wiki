## Extension methods

### Collection extensions

- [DistinctBy](https://github.com/marcominerva/TinyHelpers/blob/master/src/TinyHelpers/Extensions/CollectionExtensions.cs#L6)

```
public record class Person(string FirstName, string LastName, string City);

var people = new List<Person>
{
    new("Marco", "Minerva", "Taggia"),
    new("Andrea", "Bianchi", "Taggia"),
    new("Marco", "Minerva", "Taggia")
};

var distinctPeople = people.DistinctBy(p => new { p.FirstName, p.LastName });
// Extracts Marco Minerva and Andrea Bianchi
```
_Available only on .NET Standard 2.0. Starting from .NET 6.0, it is included in the Base Class Library_
# C# JSON Serialization with System.Text.Json

This lesson introduces reading and writing JSON data with `System.Text.Json`, the built-in JSON library of modern .NET.

Related wiki pages:

- Async file I/O: `CSharp-Async-FileIO-ReadAllTextAsync.md`
- Async HTTP client: `CSharp-Async-HttpClient-Example.md`
- Nullability basics: `CSharp-Nullability-Basics.md`

Official docs:

- System.Text.Json overview: https://learn.microsoft.com/dotnet/standard/serialization/system-text-json-overview

---

## 1. Serialize an object to JSON

```csharp
using System.Text.Json;

public class Person
{
    public string Name { get; set; } = "";
    public int Age { get; set; }
}

var person = new Person { Name = "Alice", Age = 30 };

string json = JsonSerializer.Serialize(person);
Console.WriteLine(json); // {"Name":"Alice","Age":30}
```

- Only public properties are serialized by default.
- Public fields are ignored by default.

---

## 2. Deserialize JSON to an object

```csharp
using System.Text.Json;

public class Person
{
    public string Name { get; set; } = "";
    public int Age { get; set; }
}

string json = @"{""Name"":""Bob"",""Age"":25}";

Person? person = JsonSerializer.Deserialize<Person>(json);

if (person is not null)
{
    Console.WriteLine($"{person.Name} is {person.Age} years old.");
}
```

- `Deserialize<T>` can return `null` (e.g. for a JSON `null`), so always check the result (`CSharp-Nullability-Basics.md`).
- Malformed JSON throws `JsonException` — wrap the call in `try`/`catch` for data from untrusted sources (`CSharp-Exceptions-TryCatch.md`).

---

## 3. Control the output with `JsonSerializerOptions`

```csharp
using System.Text.Json;

var person = new Person { Name = "Alice", Age = 30 };

var options = new JsonSerializerOptions
{
    WriteIndented = true,
    PropertyNamingPolicy = JsonNamingPolicy.CamelCase
};

string json = JsonSerializer.Serialize(person, options);
Console.WriteLine(json);
// {
//   "name": "Alice",
//   "age": 30
// }
```

- `WriteIndented` pretty-prints the output.
- `PropertyNamingPolicy = JsonNamingPolicy.CamelCase` renames members like `Name` to `name`.
- Reuse one shared options instance; creating a new one per call disables caching and is slower.

---

## 4. Persist JSON to a file asynchronously

```csharp
using System.Text.Json;

var person = new Person { Name = "Alice", Age = 30 };

await File.WriteAllTextAsync("person.json", JsonSerializer.Serialize(person));

string json = await File.ReadAllTextAsync("person.json");
Person? loaded = JsonSerializer.Deserialize<Person>(json);

if (loaded is not null)
{
    Console.WriteLine(loaded.Name);
}
```

- Combine serialization with the async file I/O from `CSharp-Async-FileIO-ReadAllTextAsync.md`.
- The same pattern works for HTTP data, e.g. deserializing a response body (`CSharp-Async-HttpClient-Example.md`).

---

## 5. Good practices

- Check the result of `Deserialize` for `null` before using it.
- Catch `JsonException` when deserializing external or user-supplied data.
- Reuse `JsonSerializerOptions` instances instead of creating new ones per call.

---

## 6. Next steps

- Use `[JsonPropertyName]` and `[JsonIgnore]` attributes to rename or exclude members.
- Explore converters for `DateTime`, enums, and other special types.
- Consider Newtonsoft.Json only if System.Text.Json lacks a feature you need.

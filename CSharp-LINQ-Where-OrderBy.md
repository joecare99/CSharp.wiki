# C# LINQ: Filtering with `Where` and Sorting with `OrderBy`

> This file will later be renamed from `Lesson02.12.2025.md` to something like `CSharp-LINQ-Where-OrderBy.md`.

## 1. Overview

LINQ (**L**anguage **IN**tegrated **Q**uery) adds query capabilities directly to C#. Two of the most important operations are:

- `Where` – filter items by a condition
- `OrderBy` / `OrderByDescending` – sort items by a key

Related wiki pages:

- General C# topics: `CSharpBible.md`
- Collections and generics: maybe `CSharpBible-Libraries.md`
- MVVM data usage: `CSharpBible-MVVM-Basics.md`

Official docs:

- LINQ (C#): https://learn.microsoft.com/dotnet/csharp/programming-guide/concepts/linq/
- Standard query operators: https://learn.microsoft.com/dotnet/csharp/programming-guide/concepts/linq/query-syntax-and-method-syntax-in-linq

---

## 2. `Where` – filter a sequence

`Where` returns all elements that satisfy a given predicate.

```csharp
using System;
using System.Collections.Generic;
using System.Linq;

int[] numbers = { 1, 2, 3, 4, 5 };
int threshold = 3;

IEnumerable<int> filtered = numbers.Where(x => x > threshold);

foreach (int n in filtered)
{
    Console.WriteLine(n); // 4, 5
}
```

Notes:

- The lambda `x => x > threshold` is of type `Func<int, bool>`.
- `Where` returns an `IEnumerable<T>`; the query is **deferred** and executed when you enumerate (e.g. `foreach`, `ToList()`).

If you want a list, call `ToList()`:

```csharp
List<int> filteredList = numbers.Where(x => x > threshold).ToList();
```

### Common predicate types

In modern C# you typically use `Func<T, bool>` instead of `Predicate<T>`:

- `Func<int, bool>` – takes an `int`, returns `bool`
- `Func<string, bool>` – takes a `string`, returns `bool`

Example with objects:

```csharp
record Person(string Name, int Age);

var people = new List<Person>
{
    new("Alice", 25),
    new("Bob", 17),
    new("Carol", 30)
};

var adults = people.Where(p => p.Age >= 18);
```

You will often combine `Where` with other operators like `OrderBy`, `Select`, `Any`, or `Count` (see LINQ overview in `CSharpBible-Libraries.md` if present).

---

## 3. Sorting with `OrderBy` and `OrderByDescending`

For LINQ sequences you usually use `OrderBy` instead of `List<T>.Sort`.

```csharp
using System;
using System.Collections.Generic;
using System.Linq;

List<int> numbers = new() { 5, 3, 1, 4, 2 };

// Ascending
IEnumerable<int> sortedAsc = numbers.OrderBy(x => x);

// Descending
IEnumerable<int> sortedDesc = numbers.OrderByDescending(x => x);

Console.WriteLine("Ascending:");
Console.WriteLine(string.Join(", ", sortedAsc)); // 1, 2, 3, 4, 5

Console.WriteLine("Descending:");
Console.WriteLine(string.Join(", ", sortedDesc)); // 5, 4, 3, 2, 1
```

Key points:

- `OrderBy` and `OrderByDescending` do **not** modify the original collection; they return a new ordered sequence (`IEnumerable<T>`).
- The key selector (`x => x`) can project any value to sort by (e.g. `p => p.Name`, `p => p.Age`).

For in-place sorting of a `List<T>` you can still use `List<T>.Sort`:

```csharp
List<int> list = new() { 5, 3, 1, 4, 2 };
list.Sort(); // modifies the list in-place
```

Official docs for ordering operators: https://learn.microsoft.com/dotnet/csharp/programming-guide/concepts/linq/sorting-data

---

## 4. Combined example: filter and sort

```csharp
using System;
using System.Collections.Generic;
using System.Linq;

record Product(string Name, decimal Price);

class Program
{
    static void Main()
    {
        var products = new List<Product>
        {
            new("Keyboard", 49.99m),
            new("Mouse", 19.99m),
            new("Monitor", 199.99m),
            new("USB Cable", 4.99m)
        };

        decimal minPrice = 20m;

        var result = products
            .Where(p => p.Price >= minPrice)   // filter
            .OrderBy(p => p.Price);            // sort ascending by price

        foreach (var p in result)
        {
            Console.WriteLine($"{p.Name}: {p.Price:C}");
        }
    }
}
```

This pattern (filter → sort → project with `Select`) is common in LINQ-heavy code, including MVVM view models (see `CSharpBible-MVVM-Standard.md`).

---

## 5. Next steps

- Read about other LINQ operators in the official docs and in `CSharpBible-Libraries.md`.
- Apply these concepts to collections used in your MVVM view models (`CSharpBible-MVVM-Basics.md`).
- Continue with error handling concepts from the exceptions lesson (`CSharp-Exceptions-TryCatch.md`, renamed from the first lesson).


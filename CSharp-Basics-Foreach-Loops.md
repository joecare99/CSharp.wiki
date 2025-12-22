# C# Basics: `foreach` Loops

This lesson explains how to use `foreach` to iterate over collections.

Related wiki pages:

- Collections and lists: `Lesson13.12.2025.md` (to be renamed to a List-focused file), `CSharpBible-Libraries.md`

Official docs:

- `foreach` in C#: https://learn.microsoft.com/dotnet/csharp/language-reference/keywords/foreach-in

---

## 1. Simple `foreach` over a list

```csharp
using System;
using System.Collections.Generic;

public class MyListExample
{
    public static void PrintList(List<int> numbers)
    {
        foreach (int number in numbers)
        {
            Console.WriteLine(number);
        }
    }

    public static void Main(string[] args)
    {
        List<int> myNumbers = new List<int> { 1, 2, 3, 4, 5 };
        PrintList(myNumbers);
    }
}
```

---

## 2. When to use `foreach`

Use `foreach` when you want to process each element of a collection without changing the collection structure.

If you need an index, use a `for` loop:

```csharp
List<string> names = new() { "Alice", "Bob", "Charlie" };

for (int i = 0; i < names.Count; i++)
{
    Console.WriteLine($"Name at index {i}: {names[i]}");
}
```

---

## 3. Next steps

- Combine `foreach` with LINQ operators from `CSharp-LINQ-Where-OrderBy.md` and `Lesson10.12.2025.md`.
- Experiment with `foreach` on arrays and dictionaries.



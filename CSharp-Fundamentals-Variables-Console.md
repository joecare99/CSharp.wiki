# C# Fundamentals: Variables, Types, and Console I/O

This lesson gives a short overview of variables, common types, and basic console input/output.

Related wiki pages:

- Overview: `CSharpBible.md`
- I/O basics: `CSharp-Basics-ConsoleWriteLine-DateTime.md`, `Lesson20.12.2025.md` (to be renamed)

Official docs:

- C# fundamentals: https://learn.microsoft.com/dotnet/csharp/fundamentals/

---

## 1. Variables and data types

```csharp
int age = 30;
string name = "Alice";
double price = 99.50;
bool isActive = true;
```

Common types:

- `int` – whole numbers
- `string` – text
- `double` – floating-point numbers
- `bool` – `true` / `false`
- `decimal` – high-precision decimal, good for money

---

## 2. Simple console I/O

```csharp
using System;

public class Example
{
    public static void Main(string[] args)
    {
        Console.Write("Please enter your name: ");
        string? inputName = Console.ReadLine();

        Console.WriteLine("Hello, " + inputName + "!");
    }
}
```

Notes:

- `Console.Write` prints without a newline.
- `Console.ReadLine` reads a full line of text.

---

## 3. Basic class and fields

```csharp
public class Person
{
    public int Age;
    public string Name = string.Empty;
}

public class Program
{
    public static void Main(string[] args)
    {
        var person = new Person();
        person.Age = 30;
        person.Name = "Alice";

        Console.WriteLine(person.Name);
    }
}
```

In more advanced code you will usually use **properties** instead of public fields; see `Lessons.md` (to be renamed to a properties-focused file) and `CSharp-Properties-Init.md` when available.

---

## 4. Next steps

- Explore `if` and loops (`for`, `while`) in other lessons in this wiki.
- Practice by writing a small program that asks for age and prints a different message based on the value.



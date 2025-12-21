# CSharp Fundamentals: Introduction to Properties

**Welcome to this introductory tutorial on Core C# Features!** This document will cover some fundamental concepts and examples to build a solid
foundation for your C#. We'll be focusing on properties, structs, and simple naming conventions.

---

## What are Properties?

Properties are a powerful and recommended way in C# to define data accessible *through* the object's constructor and methods. They don't store the
underlying data directly; instead, they return the *value* of the data when requested. This leads to more maintainable and testable code.

**Benefits of Using Properties:**

*   **Encapsulation:** Data belongs to the object. You control its access and modification.
*   **Read-Only Access:**  They act as a form of data validation, making it easier to maintain the structure of your objects.
*   **Testability:** Easier to unit test because you interact with the data through the property.
*   **Code Reusability:** Properties promote re-use within similar code.

**Let's see a simple example:**

```csharp
using System;

public class Product
 {
   public string Name { get; set; } // Default value is null. You *must* set it when populating your object
   public int Price { get; set; }
 }
 ```

```csharp
public class Program
 {
     public static void Main(string[] args)
     {
          var product = new Product {};

            //Set the name of the product to "Example Product"
            product.Name = "Example Product";
            //Set the price to 9.99
            product.Price = 9.99;

             Console.WriteLine("Product Name: " + product.Name);  // Output: Product Name: Example Product
            Console.WriteLine("Product Price: " + product.Price); // Output: Product Price: 9.99
     }
  }
 ```

---

## Defining Properties Using `get` and `set`

Properties can be defined using the `get` and `set` keywords. `get` retrieves the property's value, and `set` assigns a new value.

**Example:**

```csharp
public class Person
 {
    public string Name { get; set; }
    public int Age { get; set; }

}
```

```csharp
public class Program
 {
    public static void Main(string[] args)
    {
        var person = new Person { Name = "Alice", Age = 30 };

        //Get the name
         Console.WriteLine(person.Name);

        //Set the name
         person.Name = "Alice Doe";

    }
 }
```

**Output:**
```
Alice
Alice Doe
```

---

## Structs - Structs for Simple Data Structures

A struct is similar to a class, but it doesn't have a constructor. Its members only have default values. Structs are used when data is going to be
very lightweight and designed to be used where these elements will already be known, avoiding duplication of information.

```csharp
using System;

public struct Rectangle
{
    public decimal Width;
    public decimal Length;

    public Rectangle(decimal width, decimal length)
    {
        Width = width;
        Length = length;
    }
}

public class Program
{
    public static void Main(string[] args)
    {
        Rectangle rectangle = new Rectangle(10, 5);
        Console.WriteLine("Width: " + rectangle.Width); //Output : Width: 10
        Console.WriteLine("Length: " + rectangle.Length);
    }
}
```

---
##  Naming Conventions (Encapsulation) - The Key to Good Code

A well-organized structure improves code maintainability and makes it easier to understand. Here's a recommended pattern:

*   **Pascal Case:**  Words starting with a lowercase letters, followed by an uppercase letter (e.g., `ProductName`, `CustomerAddress`) – This is
generally preferred for named parameters and class methods.
*   **Camel Case:**  Lowercase and alphanumeric characters (e.g., `MyProperty`, `CalculateResult`) – Typically used for member access (methods).

**Example:**

```csharp
public class Database
{
    public string Name;
}
```

---

**Important Considerations & Next Steps**

*   **Methods:**  Properties often define *methods* (public getter/setter) associated with data.
*   **Value vs. Type:** Properties provide *value* (the data you actually want to store) to be referenced.  The compiler automatically generates
code to return these values from methods that access properties.
*   **Immutability:** Properties can also be used to specify that a property's value cannot be changed after initialization.

**Resources:**

*   Microsoft C# Documentation:
[https://learn.microsoft.com/en-us/dotnet/csharp/property-basics?view=samples-csharp](https://learn.microsoft.com/en-us/dotnet/csharp/property-basic[https://learn.microsoft.com/en-us/dotnet/csharp/property-basics?view=samples-csharp](https://learn.microsoft.com/enus/dotnet/csharp/property-basics?view=samples-csharp)
*   C#TutorialsPoint:
[https://www.csharptutorialpoint.com/concepts/c-properties-example](https://www.csharptutorialpoint.com/concepts/c-properties-example)


Let me know if you want to delve deeper into specific concepts like:

*   Properties vs. Methods
*   Working with collections with properties
*   Understanding generics with Properties.
# C# 101: Basic Data Types and Variable Assignment - A Quick Start

**Introduction:**

Welcome to a foundational introduction to C#, covering basic data types and how to assign values to them. This is a good start for those exploring .NET development, particularly within the Unity engine.  Let's focus on getting you comfortable with the essentials first.

**1. Basic Data Types in C#:**

C# has built-in data types that allow us to store and manipulate data in our programs. Here’s a rundown of some important ones:

*   **`int`:** Whole Numbers (signed and unsigned, typically positive) -  Example: `10`, `-5`, `0`.
*   **`double`:**  Floating-point numbers (both positive and negative) –  Often used for numbers that require more precision than `float`. Example: `3.14`, `-2.7`.
*   **`string`:** Text – Consists of characters enclosed in single or double quotes. Example: `'Hello'` , `"My Name"`
*   **`bool`:**  True or False –  Used for indicating a state or condition.
*   **`char`:**  A single Unicode character – Represents a single character.  Often used to represent a single letter.

**2.  Variable Declaration and Assignment**

Variables in C# are ways to store a value.  To declare and assign a variable, you utilize a few key constructs:

*   **`var`:**  The `var` keyword automatically infers the data type.  Use it when you *know* the data will be a particular type.  It's good for making code more readible and concise when you're primarily assigning a simple type (like `int`).

*   **Type Casting (using `as`):**  You explicitly specify the type when assigning to a variable.

Let's walk through an example:

```csharp
using System;

namespace BasicConcepts
{
    // Declaring a string variable named 'greeting'
    public class Program
    {
        public static void Main(string[] args)
        {
            // Assigning a string to the 'greeting' variable.
            var greeting = "Welcome to C#!";

            // Displaying the greeting
            Console.Write(greeting);
        }
    }
}
```

*Explanation:*
  * `var greeting = "Welcome to C#!";` declares a variable named `greeting` that can hold a string value.
  * In the `Main` function, the code assign a string to the `greeting` variable named `greeting`, and then write it to the console.

**3.  Practice! Let's Create Simple Variables:**

**Step 1:** Create a new C# file named `variables.cs`.

**Step 2:**  Open the file using an Integrated Development Environment (IDE). In Visual Studio, you can create a new C# project and then add a new C# file.  In VS Code, you can create a new `.cs` file, and paste in the following:
```csharp
using System;

public class Example
{
    public static void Main(string[infer] args)
    {
       Console.WriteLine("Hello, World!");
    }
}
```
**Step 3:** Compile and run the code.  The code will print to the console: `Hello, World!` to the console

**4. Understanding Variable Types (A Little Deeper)**

Let's quickly talk about what a type *is* in C#.  A type describes a class of items in your computer. For example, 'integer' and 'string' are both types. C#'s type system is very strict which makes it much easier to work with things. 

**5. Resource:**

*   To run this code, you'll need a C# IDE like Visual Studio (Community or Ultimate), or VS Code with a C# extension.

To run code on your own machine and test, create a basic Windows Command prompt application. You can do it with the command line as below:

Open your command Prompt or PowerShell
Then type  `c# -file "variables.cs"` and press Enter.

**Explanation:**
*   `c#` executes the C# code.
*   `-file "variables.cs"` tells the compiler to compile the `variables.cs` file.

**Conclusion:**

This is just a quick introduction to basic C# concepts.   You can continue learning by exploring topics such as:

*   Conditional Statements (`if`, `else`)
*   Loops (`for`, `while`)
*   Functions
*   Classes and Objects

Resources:

*   Microsoft C# documentation: [https://learn.microsoft.com/en-us/dotnet/csharp/](https://learn.microsoft.com/en-us/dotnet/csharp/)
*   Stack Overflow: [https://stackoverflow.com/](https://stackoverflow.com/)

---

Let me know if you want more advanced topics or a more guided tutorial!  Also, you can tell me if there's any particular area you'd like to delve deeper.  Do you want a code example focusing on a specific concept (like variables or data types)?


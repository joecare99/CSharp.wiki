# CSharp for Beginners: Simple `Console.WriteLine`

## Introduction to C#.

Okay, let's dive into C#.  It might seem complicated at first, but it's fundamentally powerful and useful, even if you don't necessarily become a professional developer.  Today we'll cover the basics: `Console.WriteLine` – a simple but excellent tool for displaying text output to your console window.

## Setting the Date

We want to tell you today's date, so let's use the `DateTime` class.  

```csharp
using System;

public class Example
{
  public static void Main(string[] args)
  {
    // Create a DateTime object
    DateTime now = newDateTime(2024, 12, 6);  // 2024-12-06

    // Print the date
    Console.WriteLine("Today is: {0}", now);
  }
}
```

Let's break this down:
1.  `using System;` – Imports the `System` namespace;  This gives us access to essential classes like `DateTime`.
2.  `public class Example` – Defines a C# class called `Example`. Everything inside the curly brackets goes into the class.
3.  `public static void Main(string[] args)` – This is the starting point of the program. `Main` is the method where C# resumes running the program logic.  `static` means the `Main` method belongs to the `Example` class, not to any specific instance of the class.  `string[] args` is an array of strings passed as arguments to the program, typically from the command line.
4.  `DateTime now = newDateTime(2024, 12, 6)`  – This line creates a `DateTime` variable named `now` and initializes it with the date 2024-12-06. You can create `DateTime` objects to represent specific times and date/time values.  We use the constructor `newDateTime()` to create an object that represents a specific date.
5.  `Console.WriteLine("Today is: {0}", now);` – This line displays the date on the console window using the `Console.WriteLine` function. `{0}` is a * placeholder*. In this context, it will be replaced with the value of the `now` variable. `Console.WriteLine()` automatically adds a newline character at the end of the output.

## Running the Code

To run this program, you'll need to compile and execute it. You can do that using the .NET SDK you have installed.

1.  **Save the Code:** Save the code above as a file named `Example.cs` (or a similar name - the extension should be .cs).
2.  **Compile:**  Open a command prompt or terminal, navigate to the directory where you saved the file, and use the `csc` command:

   `csc Example.cs`  This will compile your code into an executable called `Example.dll`.

3.  **Run:** Execute the compiled program: `Example.exe`  (on Windows) or `./Example.exe` on Linux/Mac (assuming you're in an appropriate terminal environment).  You should see the output:

   ```
   Today is: 2024-12-06
   ```

## Further Learning

Here are a few more things you can explore:

* **`DateTime` constructor:** Understand the different constructor options – `DateTime(year, month, day)` for a specific date, `DateTime(year, month, day, hour, minute, second)` for a specific date and time.
* **`DateTime` formatting:** Use the `DateTime.ToString()` method to format a `DateTime` object into a more readable string.
* **`Console.ReadLine`:** If you want to take user input, use  `Console.ReadLine()` from another file to get a full line of the input.

## Resources for Further Exploration:

* [Microsoft's C# Tutorials (Official)](https://learn.microsoft.com/en-us/dotnet/csharp/tour-of-csharp): [https://learn.microsoft.com/en-us/dotnet/csharp/tour-of-csharp/](https://learn.microsoft.com/en-us/dotnet/csharp/tour-of-csharp/)
* [Tutorialspoint C# Tutorial](https://www.tutorialspot.com/dotnet/csharp/tutorial):  [https://www.tutorialspot.com/dotnet/csharp/](https://www.tutorialspot.com/dotnet/csharp/)

---

**Explanation of Key Concepts Illustrated in this Code:**

* **`using System`:** This line brings the `System` namespace into scope, which contains essential classes like `DateTime`.
* **`DateTime` Class:**  A C# class for working with dates and times.  It's a fundamental object used extensively in C#.
* **`newDateTime(year, month, day)`:** This creates a `DateTime` object representing a particular date and time. The arguments pass in the desired `year`, `month` and `day`.
* **`Console.WriteLine()`:**  A function that displays output on the screen.
* **Placeholder `{0}`:** The  `'{0}'`  is placeholders for a string value in the `Console.WriteLine()` statement.
```

I hope this gives you a good introductory introduction to C# using `Console.WriteLine`.  Let me know if you'd like to delve deeper into a specific topic!



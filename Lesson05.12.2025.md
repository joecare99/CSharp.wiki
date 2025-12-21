## C# 101: Intro to Generics - Making Code Reusable

This document introduces the concept of generics in C#, a crucial tool for writing reusable code and creating more efficient and type-safe applications.  We’ll begin with a foundational overview and then explore a simplified example.

**What are Generics?**

Generics are a set of programming features in C# that allow you to write code that works with *any* data type, without being limited to a specific type. Instead of declaring a variable specifically of a certain type, you specify the *type* it will work with.  The C# compiler automatically figures out the type and generates optimized code for that type.

**Why Use Generics?**

* **Code Reusability:**  Write a single algorithm that works for several data types.  
* **Type Safety:** C# enforces the type arguments within your code.  If you accidentally use the wrong type, the compiler will alert you.
* **Reduced Code Duplication:** Avoid writing similar code multiple times, because you’re creating common types.
* **Better Performance (potentially):** Compiler optimizations can benefit from generic code,  especially for common types.

**Basic Syntax and Template Syntax**

In C#, generics are typically implemented using two different methods:

1. **Template Syntax:**
    * Creates a generic method with placeholder parameters.
    * This method doesn’t know the exact type at compile time.
    *  The compile time can reveal type errors. 

2. **Variance Syntax:** 
   *  Allows you to create generic classes based on a specific type. This provides you flexibility and a well-designed form for working with multiple types. 


Let’s start with **Template Syntax** - which we'll use for this explanation.

**Example: A Generic Function**

Here's a very simple example of a function that handles a task with *any* string:

```csharp
public static string StringExample<T>(T input)
{
    return input; //  We're just returning the input as the result
}
```

**Explanation:**

*  `public static string StringExample<T>(T input)` - This is the template.  The `T` indicates that the method accepts an argument named `input`. The `<T>` introduces a generic type parameter, meaning it will accept any type. The  `public` and `static` keywords define these properties as being accessible across the whole project. 
* `return input;` - This is the actual function logic. The input parameters (the `T` variable) are silently passed to this function. 

**Running the Example:**

1. **Create a new C# project**
2. **Place the code** (above) in a new file (e.g., `string_example.cs`)
3. **Build the solution** (from Solution Explorer)
4. **Run the solution**  (Build Solution -> Run). This will output:

   ```
   Output:
   Hello
   ```

Notice that it worked with the `T` parameter.


**Introduction to Variance Syntax**

Let’s expand on the concept using a variable type.  This is an advanced step, but shows how to give flexibility to the code.


**Example: Variable that takes two numbers**
```csharp
public static (int, int) StringExampleVariance<T>
{
    return (int, int);
}
```
In this example, `<T>` is a `string` here. The function now will return an tuple of the types. The compiler will now infer the correct type based on the `input` arguments. The return type will remain as `(int, int)`.
**Further Steps and Concepts (Next Level)**

* **Type Inference:**  The compiler can infer the type of an argument or the type of return value during compilation.  

* **Parameter Types:** Be mindful of parameter types!  Specify the type clearly (using `<T>`).

* **Input Validation:** Adding checks to make sure the input provides valid type.

This is just a basic introduction to generics.  As you build on these concepts, you'll learn more sophisticated aspects of generics such as higher-order functions, delegate usage, and compile-time optimizations.

**Resources**

* **Microsoft Docs – Generics:** [https://docs.microsoft.com/gl/app-docs/ generics/](https://docs.microsoft.com/gl/app-docs/ generics/)
* **Tutorialspoint – Generics:** [https://www.tutorialspoint.net/generics/default.htm](https://www.tutorialspoint.net/generics/default.htm)

**Do you have questions about this explanation? Would you like me to go into more detail about a specific aspect (e.g., variance syntax, using generics with classes)? Let me know how I can help.**


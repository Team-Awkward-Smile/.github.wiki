Every project created by the team must follow these guidelines to improve consistency and efficiency. Besides the conventions defined here for writing code, the following also applies:

* **IDE**: Visual Studio 2022
* **Engine Version**: Godot v.4.0.2 Mono
* **Language**: C#


# General Coding Conventions
For the most part, the [default C# conventions](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/coding-style/coding-conventions) must be used. Everything related to the code, such as the names of classes, variables, interfaces, etc., must follow the C# standard. Everything related to Godot itself, like folders names and structures for instance, must follow [Godot Best Practices](https://docs.godotengine.org/en/stable/tutorials/best_practices/index.html).

# Variable Typing
Whenever possible, opt to use the `var` keyword. While it doesn't save much space when used with primitive types, it can make the code a lot cleaner when used with custom classes, or types with generic arguments. It also makes every variable declaration start with the same "prefix", making it easier to identify. For example, instead of writing:

``` c#
int a = 10;
string b = "some string";
Dictionary<int, string> myDictionary = new Dictionary<int, string>();
MyCustomClass myClass = new MyCustomClass();
```

Do:

``` c#
var a = 10;
var b = "someString";
var myDictionary = new Dictionary<int, string>();
var myClass = new MyCustomClass();
```

# New Lines
To improve readability, the code should be split in smaller blocks, and empty lines should be used to separate those blocks. Those blocks are not entirely defined, but can be, for example: variable declaration, method call, return, etc.

Instead of writing:
``` c#
var a = 10;
var b = "string";
b += a;
var c = SomeMethod(b);
return c;
```

Do:
``` c#
var a = 10;
var b = "string";

b += a;

var c = SomeMethod(b);

return c;
```

New lines must also be added when opening/closing brackets, to separate the code block below it from the start of the if/else/for/etc.

For example, instead of doing:

``` c#
if(someCondition) {
   // ...
} else if(anotherCondition) {
   // ...
} else {
   // ...
}
```

Do:

``` c#
if(someCondition) 
{
   // ...
} 
else if(anotherCondition)
{
   // ...
} 
else 
{
   // ...
}
```

When initializing an object with some values, each property must be placed in a new line, including the brackets. For example, instead of:

``` c#
var newObj = new MyObj() { Name = "Obj_1", Size = Size.Big, Position = new Vector3(0f, 0f, 0f) }
```

Do:


``` c#
var newObj = new MyObj() 
{ 
   Name = "Obj_1", 
   Size = Size.Big, 
   Position = new Vector3(0f, 0f, 0f) 
}
```

Other cases may be included here in the future, but those are the main ones. Also, avoid adding new lines when they're not followed by a new block, and avoid adding more than 1 new line at a time. For example, instead of:

``` c#
private void MyMethod()
{
   // ...
   return;

}


private void AnotherMethod()
{
   // ...
}
```

Do:

``` c#
private void MyMethod()
{
   // ...
   return;
}

private void AnotherMethod()
{
   // ...
}
```

# Variables and Their Names
Variables must be declared whenever the return value of a method is used more than once in the same method, or is used multiple times in the same class. Variables' names must be descriptive enough to show what that variable is used for, but you don't need to explain in details what a variable is for using it's name alone. There's not a set rule for this, but avoid having gigantic names, or names with a bunch of simplifications. Common simplifications are fine, like "obj" instead of "object", but even then consider using the full name. Variables with a name consisting of a single letter must only be used in loops.

``` c#
var o = new MyObject(); // Bad
var myObj = new MyObject(); // Good
var myObject = new MyObject(); // Better

public void Start() // Bad
{
   var position = GetNode<TextureRect>("Background").Position;
   var texture = GetNode<TextureRect>("Background").Texture;
   var flipH = GetNode<TextureRect>("Background").FlipH;
   var flipV = GetNode<TextureRect>("Background").FlipV;
}

public void Start() // Good
{
   var background = GetNode<TextureRect>("Background");
   var position = background.Position;
   var texture = background.Texture;
   var flipH = background.FlipH;
   var flipV = background.FlipV;
}
```

# Comments
Comments can be used when part of the code does not seem intuitive enough to be understood just by variables' and methods' names. Comments must be places above the code it's explaining, in it's own line. If the explanations gets too big, you can use a `/* */` block comment instead. Avoid making unnecessary comments when the code is self-explanatory. If you make changes to the code, remove the old code instead of just commenting it out. This can be done while prototyping or testing changes, but commented code must not be committed to the main branch.

Every method must have an XML summary above it. This can be done easily with Visual Studio by typing `///` above a method. The summary must contain what the method does, as well as descriptions of each parameter (if any), and return (if any). Doing this will allow Visual Studio to create a little popup when hovering over the method's name from anywhere in the code, improving readability and reducing the amount of comments needed to explain why the method is being called.

# Access Modifiers
Every property and method from every class must be accessible only by the needed resources. For the most part, private variables and method must be set to `private` when it's meant to be used only by the class it's part of. If a method needs to be accessed by another class, first think if this is really the case. If it is, then the method can be declared as `public`. Properties are an exception. If the property is supposed to be edited in the Editor and not from anywhere else, declare it as `[Export] private`. This sets the variable to private, but allow it's value to be updated from the Editor. If a property absolutely needs to be accessed from another class, you can set it to `public`, with the appropriate Get/Set. For instance, if a property is supposed to be read from somewhere else, but it's value should only be update the the class itself, it must be declared as `{ get; private set; }`.

While this may seem overly dramatic and pointless, defining how each part of the code can be accessed can help us avoid problems in the future if, for example, a property was updated somewhere it was not supposed to.

# Performance
Even though most of our games are graphically simple, it's always nice to keep performance in mind when writing code. 

* **Use Enums whenever possible**: If you're in a position where a method can work differently depending on the situation, consider creating an Enum instead of using strings or "magic numbers". Enums are treated as numbers by the system, but can be read like string by us, combining the speed of numbers with the readability of strings 
``` c#
// ...
SetShootingMode("automatic"); // Bad
SetShootingMode(0); // Horrible, never do this
SetShootingMode(ShootingMode.Automatic); // Good
// ...
```
* **Use Linq when dealing with Collections**: Language-Integrated Queries, or Linq for short, is a library that allows you to perform a series of complex functions with Collections (like Lists, for example). For game development, most of those functions are useless, but overall Linq is preferred when dealing with sorting or retrieval of data from a Collection. For example, to retrieve a value from a List of integer numbers without Linq, you would need to loop through every element, like so:

``` c#
foreach(var element in myList)
{
   if(element == desiredNumber)
   {
      return element;
   }
}
```

With Linq, the above method can be written as:

``` c#
return myList.Where(e => e == desiredNumber).First();
```

This is just a simple example. Linq allows you to perform Unions, cast the element(s) to another type, find elements using multiple conditions, and many other things that can be used to speed up and increase the performance of operations on Collections.
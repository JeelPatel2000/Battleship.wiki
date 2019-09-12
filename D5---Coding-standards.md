# Battleship Code Analysis
    D1 - Creating Trello Board
    D2 - Creating Toggl Team Project
    D3 - Adding VB.net base code
    D4 - Tools for converting VB to C#
    D5 - Coding Standards
    D6 - List of files with description
    D7 - Fixing Bugs
    D8 - Documentation


## D5 - Below are our coding standards Which we Use in our project
### 1. Name Conventions:
* use Pascal Casing for class names and method names. 
* use camel Casing for method arguments and local variables.  
* Avoid using abbreviations unless the full name is excessive, no longer than 5 characters, and must be widely known or accepted.
* Try to prefix Boolean variables and properties with “Can”, “Is” or “Has”.
* Always match Class name and file name. For Example - battleship.cs => public void battleship
* Interface Pascal Case. Always prefix interface name with capital “I”.
* Method Pascal Case. Try to use a Verb or Verb-Object pair.
* Delegate or Event Treat as a Field. Choose appropriate Field access-modifier above.  
* Parameter Camel Case.
* Do not use Hungarian Notation.
* Do not include the parent class name within a property name.
* Use uppercase for two-letter abbreviations, and Pascal Case for longer abbreviations.
* Variable and properties should describe an entity not the type of size.
### 2. Coding Style
* Never declare more than 1 namespace per file.
* void putting multiple classes in a single file. 
* Always place curly braces ({ and }) on a new line.
* Always use curly braces ({ and }) in conditional statements 
* Always use a Tab & Indention size of 4.
* Declare each variable independently – not in the same statement. 
* Place namespace “using” statements together at the top of file.
* Only declare related attribute declarations on a single line, otherwise stack each attribute as a separate declaration.
* Append folder-name to namespace for source files within sub-folders. 
* Recursively indent all code blocks contained within braces. 
### 3.Language Usage
* Always use the built-in C# data type aliases, not the .NET common type system (CTS).
* Try to use decimal when fractional numbers must be rounded to a fixed precision for calculations.
* Try to use int for any non-fractional numeric values that will fit the int datatype - even variables for nonnegative numbers.
* Never declare an empty catch block.
* Avoid specifying the type for an en-um - use the default of int unless you have an explicit need for long (very uncommon).
* Use loops or nested loops.
* Only declare member variables as private.
* Try to initialize variables where you declare them.

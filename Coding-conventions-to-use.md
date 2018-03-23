The selected coding convention will follow microsofts recommendation off of their website found at https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/inside-a-program/coding-conventions

Layout conventions we will be using:

-Indenting code using 4 character spaces

-Every Declaration in our code will use one line per. This will avoid multiple declarations on one line resulting in confusion.

-When lines are going to be running for multiple lines, e.g., a long string assignment to a variable, Each successive line must be indented to the start of the previous line, not the very left of the IDE.

-Statements must be written on their own line and must not share lines.

-When specifying properties and method definitions, a blank line must be left between the two too divide them for clarity.

- When expressions are written e.g. an if statement, Complex expressions must make use of paranthesis to group relevant data together and aid with clarity of code.
e.g. if (i*3 >= z+3 || z > i) is no good. alternatively it should be written as if ((i*3 >= z+3) || (z > i))

-Comments will be written on their own line at the start to give information to the reader. Proper grammer is to be used with comments. A white space is also to be included after the "//" and "/*"

-The use of the keyword "Var" must be used in declarations when the data type of the identifier is obvious from the right side of the statement.
When the data type is not obvious, the type declaration must be used e.g. int, string.

-In the use of loops, implicit typing must be used if the value is obvious again, declaring the type as var

-unsigned types are to be used over signed due to a greater range of positive numbers

-Try-catch statements are to be used for exception handling

-In expressions such as && and ||, use them as double digits. The use of single digits & and | causes a longer runtime as it still evaluates both expressions if the first is false.

WHen instantiating an object, use the keyword var as opposed to the class type.


Camel Case is to be used for identifiers and meaningful names on identifiers.




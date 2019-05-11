**String interpolation** is a more convenient alternative to composite formatting as implemented by the `string.Format`.
````
var name = "John";
var formatted = $"Hello, {name}!";  // "Hello, John!"
````
An interpolated string is indicated by the special $ character in front of the opening quote. The values to be injected into the format string are specified with the expressions embedded directly inside it. Although the expressions are inside the string, they are checked at compile time.

Other escape sequences, such as new line, can be used the same way as in ordinary strings: 
````
var a = 3.5
var b = 12.25
var formatted = $"{a}\n+ {b}\n= {a + b}";
````
This will result in a multiline formatted string:
````
3.5
+ 12.25
= 15.75
````
C# also supports the **verbatim string literal**. This can also be used in combination with interpolates string:
````
var a = 3.5;
var b = 12.25;
var formatted = $@"{a}
+ {b}
= {a + b}";
````
Interpolates string also support optional **alignment and formatting** components for each expression, both the alignment and the formatting component can be specified, only one of them, or neither:
````
var n = 3.5;
var alignmentAndFormatting = $"{n,5:0.00}"; // = " 3.50"
var alignmentOnly = $"{n,5}"; // = " 3.5"
var formattingOnly = $"{n:0.00}"; // = "3.50"
var neither = $"{n}"; // = "3.5"
````

# What are the Coding standards?
a set of rules and guidelines for the formatting of source code.

 For this project, the coding standards include naming conventions, internal documentation (comments) and Formatting.
For more help please click this link.
https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/inside-a-program/coding-conventions

## Comments: 

it is a piece of text that to be added so that the program will be easy to understand.

•	If the comments are written in a single line then it should begin and end in delimiter (//…. //)

•	If the comments are written in multiple lines it should begin and end in this delimiter (/*…*/)

**Example:**

**Single line delimiter:** 

     // Draw the end of the game screen shows the win or lose state //

**More than single line delimiter:**

     /* Handle the input during the end of the game. Any interaction will result in it reading in the highsSwinGame. */

Inside the delimiter, the comments should begin with uppercase letters and end with a full stop.

## Naming conventions: 

it is used for writing and editing code by following the rules
**Examples:**  

**Class and method**

separate different objects with a single empty line and insert your code properly in between the curly braces

Example:

     public class Shape

     {

       private float _x = 0;
       
       public float X
       {

          get

          {

            return _x;

          }

          set

          {

            _x = value;

          }

     }


**private:**
on creating private method, it starts with "_" underscore for naming convention

**Example:**

     private int _firstnumber;


## Formatting: 

a proper code formatting can allow us to easily understand what code has been given.

**Improper formatting:**

    for(i=0;i<j;i++){s[i]=t[i];}


**Proper formatting:**

    for (i=1;i<j;i++)

    {

       file[a] = file[t];

    }
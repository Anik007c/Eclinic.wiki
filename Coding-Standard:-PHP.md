# Coding Standard: PHP
**Naming Convention:** <br/>
**1. Variable Name:** A variable starts with '$' sign, followed by the name of the variable. A variable name must start with a letter or the underscore character. It can only contain alpha-numeric characters and underscores.

**Example:** 
 $x=2; <br/>
$txt = "Hello";

**2.Constants Name:**<br/>
A constant is an identifier (name) for a simple value. The value cannot be changed during the script.
A valid constant name starts with a letter or underscore (no $ sign before the constant name).<br/>
**Example:**
define("Greeting", "Welcome to eClinic");

**3.Function Name:**<br/>
A valid function name starts with a letter or underscore, followed by any number of letters, numbers, or underscores.<br/>
**Example:**<br/>
function functionName() {<br/>
  code to be executed; <br/>
}<br/>

**4.Class Name:**<br/>
Class is a programmer-defined data type, which includes local methods and local variables. Class is a collection of objects. Object has properties and behavior.The class name can be any valid label, provided it is not a PHP reserved word. A valid class name starts with a letter or underscore, followed by any number of letters, numbers, or underscores.<br/>
**Example:**<br/>
    class person { <br/>
 } 

**Exception:** <br/>
An exception is an object that describes an error or unexpected behaviour of a PHP script.
Exceptions are thrown by many PHP functions and classes.
User defined functions and classes can also throw exceptions.
**Example:**<br/>
function divide($dividend, $divisor) {<br/>
  if($divisor == 0) {<br/>
    throw new Exception("Division by zero");<br/>
  }<br/>
  return $dividend / $divisor;<br/>
}<br/>

**Indentation And spacing:**<br/>

Spacing and indentation should be consistent throughout your code. Many developers choose to use 4-space or 2-space indentation. In PHP, each nested statement (e.g., a statement following a "{" brace) should be indented exactly once more than the previous line's indentation.<br/>

**Line Breaks**<br/>
Opening "{" brackets should be on the same line as the function/loop/conditional header, and corresponding closing "}" brackets should be on their own line and indented to align with the indentation of the line that has the corresponding opening "{".

**Spacing in Expressions**
Place a space between operators, assignments ("=") and their operands.





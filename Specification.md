# Chapter 1: Introduction

The SHIP programming language is a high-level programming language designed to provide strong abstraction from the underlying computer details. It offers a simplified syntax and grammar, focusing on minimalism and ease of use.

## 1.1 Overview
SHIP is a general-purpose programming language that aims to simplify the process of writing code while maintaining expressiveness. It achieves this through reduced syntax and limited features, eliminating exceptions and providing a concise set of control flow statements.

## 1.2 Purpose and Goals
The purpose of SHIP is to provide a programming language that abstracts away low-level details, enabling developers to focus on problem-solving and logic rather than intricate implementation specifics. The language strives for simplicity, readability, and ease of understanding.

The goals of the SHIP programming language are as follows:
- To create a high-level language that promotes clean and concise code.
- To reduce the cognitive load on developers by minimizing language complexity.
- To provide a small set of control flow statements for effective program flow.
- To support basic data types and variable handling.
- To encourage good programming practices and maintainability.

## 1.3 Design Philosophy
The SHIP programming language follows several design philosophies to achieve its goals:

### 1.3.1 Strong Abstraction
SHIP aims to abstract away the underlying computer details, allowing developers to focus on high-level problem-solving. It provides a simplified syntax that reduces the need for explicit low-level operations.

### 1.3.2 Minimalism
The language embraces minimalism by reducing the number of language features and eliminating exceptions. This simplification results in a smaller learning curve for new developers and easier maintenance of code.

### 1.3.3 One Expression per Statement
To maintain simplicity and readability, SHIP enforces the concept of one expression per statement. Each statement focuses on a single task, improving code organization and reducing ambiguity.

### 1.3.4 Numeric Precision
SHIP only supports integer numbers and excludes decimal numbers. This choice simplifies the language implementation and reduces potential issues related to floating-point precision.

### 1.3.5 No Limits on Number Size
SHIP does not impose any limits on the size of numbers. This design choice allows developers to work with large numbers without constraints, enhancing flexibility in mathematical operations.

## 1.4 Character Encoding and Endianness
The SHIP programming language is written in UTF-8 and stored in little-endian format. This character encoding and endianness ensure consistent handling of text and data across different platforms and systems.

## 1.5 Tokenization
The SHIP language consists of various tokens used for lexical analysis and parsing. The following tokens are defined in the language:

- Keywords: `input`, `output`, `struct`, `if`, `else`, `while`, `number`, `boolean`, `true`, `false`
- Identifier tokens: Start with a letter and can be followed by letters or numbers. Represent type and variable names.
- Number tokens: Represent integers and start with a number between 1 and 9, followed by numbers.
- Single-line comment tokens: Start with `//` and continue until the end of the line.
- Multiline comment tokens: Start with `/*` and end with `*/`.
- Single-character tokens: `{`, `}`, `(`, `)`, `=`, `+`, `-`, `*`, `/`, `%`

The whitespace token represents all whitespace characters and is ignored during tokenization.

# Chapter 2: Lexical Structure

The lexical structure of the SHIP programming language defines how the source code is broken down into meaningful tokens. These tokens form the basis for the syntax and semantics of the language.

## 2.1 Character Set and Encoding
The SHIP programming language uses the UTF-8 character set for source code representation. UTF-8 ensures compatibility with a wide range of characters, allowing developers to use various alphabets, symbols, and special characters in their code. The source code is stored in little-endian format.

## 2.2 Tokens
Tokens are the building blocks of the SHIP language and represent the smallest meaningful units of code. The following tokens are recognized by the SHIP lexer:

### 2.2.1 Keywords
Keywords are reserved words that have special meaning in the language. They cannot be used as identifiers.

- `input`: Keyword used to define an input variable.
- `output`: Keyword used to define an output variable.
- `struct`: Keyword used to define a struct type.
- `if`: Keyword used to begin an if statement.
- `else`: Keyword used in an if-else statement.
- `while`: Keyword used to begin a while loop.
- `number`: Keyword representing the number data type.
- `boolean`: Keyword representing the boolean data type.
- `true`: Keyword representing the boolean value `true`.
- `false`: Keyword representing the boolean value `false`.

### 2.2.2 Identifier Tokens
Identifier tokens are used to represent type and variable names in the SHIP language. They must start with a letter and can be followed by letters or numbers. Examples of valid identifiers are `myVar`, `structType`, and `inputNumber`.

### 2.2.3 Number Tokens
Number tokens represent integer values in the SHIP language. They start with a digit between 1 and 9 and can be followed by additional digits. Examples of valid number tokens are `123`, `42`, and `987654321`.

### 2.2.4 Comment Tokens
SHIP supports both single-line and multiline comments to provide code documentation and improve readability.

- Single-line comments start with `//` and extend until the end of the line. They are used to add comments on a single line of code.

- Multiline comments start with `/*` and end with `*/`. They can span multiple lines and are used for longer comments or commenting out blocks of code.

### 2.2.5 Single-Character Tokens
SHIP recognizes several single-character tokens that have special meaning in the language:

- `{`: Opening brace used to start a block of code.
- `}`: Closing brace used to end a block of code.
- `(`: Opening parenthesis used in function or control flow statements.
- `)`: Closing parenthesis used in function or control flow statements.
- `=`: Assignment operator used to assign values to variables.
- `+`: Addition operator used for arithmetic addition.
- `-`: Subtraction operator used for arithmetic subtraction.
- `*`: Multiplication operator used for arithmetic multiplication.
- `/`: Division operator used for arithmetic division.
- `%`: Modulo operator used for calculating the remainder of division.

## 2.3 Whitespace Token
The whitespace token represents all whitespace characters such as spaces, tabs, and newlines. Whitespace is ignored during the tokenization process and is used to improve code readability.

# Chapter 3: Lexical Structure

The SHIP Programming Language has a well-defined lexical structure that defines how the source code is divided into tokens. Tokens are the fundamental building blocks of a SHIP program and represent the smallest meaningful units of the language. This chapter provides an overview of the lexical structure of the SHIP programming language.

## Tokens

In the SHIP Programming Language, the following tokens are recognized:

- **Keywords**: `input`, `output`, `struct`, `if`, `else`, `while`, `number`, `boolean`, `true`, `false`.
- **Identifier**: A sequence of letters and numbers that starts with a letter. Identifiers are used to represent type and variable names.
- **Number**: A sequence of digits representing an integer value.
- **Whitespace**: Includes spaces, tabs, and line breaks. Whitespace is ignored and serves only to separate tokens.
- **Symbols**: Certain symbols have their own token representation, including `{`, `}`, `(`, `)`, `=`, `+`, `-`, `*`, `/`, and `%`.
- **Comments**: SHIP supports both single-line and multiline comments. Single-line comments start with `//` and continue until the end of the line. Multiline comments start with `/*` and end with `*/`.

## Lexical Rules

The following rules define the lexical structure of the SHIP Programming Language:

- **Keywords**: Keywords are reserved and cannot be used as identifiers.
- **Identifiers**: Identifiers must start with a letter and can be followed by any combination of letters or numbers. They are case-sensitive.
- **Numbers**: Numbers consist of one or more digits (0-9). Decimal numbers are not supported in the SHIP Programming Language.
- **Whitespace**: Whitespace is used to separate tokens and is ignored by the compiler.
- **Symbols**: Symbols such as `{`, `}`, `(`, `)`, `=`, `+`, `-`, `*`, `/`, and `%` have their own token representation and serve specific purposes in the language.
- **Comments**: Comments are ignored by the compiler and are used for adding explanatory or descriptive text within the code.

## Tokenization

The process of tokenizing a SHIP program involves dividing the source code into individual tokens. This process is performed by the lexer, which scans the source code and recognizes the different tokens based on the lexical rules defined above.

The lexer ignores whitespace and comments, and generates a stream of tokens that represents the program's structure. These tokens are then used by the parser to analyze the program's syntax and generate an abstract syntax tree (AST).

It's important to note that the lexical structure of the SHIP Programming Language ensures that the source code can be properly parsed and interpreted by the compiler or interpreter.

## Example

Consider the following example code snippet:

```SHIP
input number x;
output number y;

struct MyStruct {
  number property1;
  boolean property2;
}

if (x > 0) {
  y = x + 10;
} else {
  y = x - 10;
}
```

In this example, the code is divided into various tokens such as keywords (`input`, `output`, `struct`, `if`, `else`), identifiers (`number`, `x`, `y`, `MyStruct`, `property1`, `property2`), symbols (`{`, `}`, `(`, `)`, `;`), and operators (`>`, `+`, `-`). The lexer tokenizes the code, ignoring whitespace and comments, and generates a stream of tokens that represent the program's structure.

## Conclusion

Understanding the lexical structure of the SHIP Programming Language is essential for comprehending how the source code is divided into tokens. The proper tokenization

 of a program's source code is a crucial step in the compilation or interpretation process, enabling the subsequent analysis of the program's syntax and semantics.

# Chapter 4: Types and Variables

In the SHIP Programming Language, variables are used to store and manipulate data. Each variable has a specific type that determines the kind of values it can hold and the operations that can be performed on it. This chapter explains the types available in SHIP and how variables are declared and used.

## Data Types

The SHIP Programming Language supports the following data types:

- **Number**: The `number` type represents mathematical integers. It does not support decimal numbers.
- **Boolean**: The `boolean` type has two possible values: `true` and `false`. It is used for logical operations and conditions.

## Variable Declaration

To declare a variable in SHIP, you need to specify its type followed by a unique identifier. The syntax for variable declaration is as follows:

```
<type> <identifier>;
```

For example, to declare a variable `x` of type `number`, you would write:

```
number x;
```

## Variable Assignment

After declaring a variable, you can assign a value to it using the assignment operator (`=`). The syntax for variable assignment is as follows:

```
<identifier> = <value>;
```

Here, `<identifier>` is the name of the variable, and `<value>` is the expression or literal value to be assigned.

For example, to assign the value `10` to the variable `x`, you would write:

```
x = 10;
```

## Variable Usage

Once a variable is declared and assigned a value, you can use it in expressions and statements throughout your program. Variables can be used as operands in mathematical and logical operations, as well as for storing and retrieving data.

For example, consider the following code snippet:

```SHIP
number x;
number y;
number z;

x = 5;
y = 3;
z = x + y;
```

In this example, three variables (`x`, `y`, and `z`) are declared of type `number`. The values `5` and `3` are assigned to `x` and `y`, respectively. The expression `x + y` is evaluated, and the result is assigned to `z`.

## Conclusion

Variables are an essential component of any programming language, allowing you to store and manipulate data. In the SHIP Programming Language, you can declare variables with specific types and assign values to them. These variables can be used in expressions and statements to perform calculations and control the flow of your program.

# Chapter 5: Control Flow

Control flow statements enable you to make decisions and repeat sections of code based on certain conditions. In the SHIP Programming Language, you can use `if`, `if-else`, and `while` statements to control the flow of execution. This chapter explains the usage and syntax of these control flow statements.

## If Statement

The `if` statement allows you to execute a block of code conditionally based on a boolean expression. If the condition is true, the code block is executed; otherwise, it is skipped. The syntax for the `if` statement is as follows:

```
if (<condition>) {
  // Code to execute if the condition is true
}
```

Here, `<condition>` is a boolean expression that evaluates to either `true` or `false`. If the condition is true, the code within the block is executed.

## If-Else Statement

The `if-else` statement extends the functionality of the `if` statement by providing an alternative code block to execute when the condition is false. The syntax for the `if-else` statement is as follows:

```
if (<condition>) {
  // Code to execute if the condition is true
} else {
  // Code to execute if the condition is false
}
```

In this case, if the condition is true, the code within the first block is executed; otherwise, the code within the second block is executed.

## While Statement

The `while` statement allows you to repeat a block of code while a certain condition remains true. The syntax for the `while` statement is as follows:

```
while (<condition>) {
  // Code to repeat while the condition is true
}
```

Here, `<condition>` is a boolean expression. As long as the condition is true, the code within the block is executed repeatedly.

## Example

Consider the following example code snippet that demonstrates the usage of control flow statements:

```SHIP
number x;
number y;

x = 5;
y = 0;

if (x > 0) {
  y = x + 10;
} else {
  y = x - 10;
}

while (y > 0) {
  output y;
  y = y - 1;
}
```

In this example, the value of `x` is `5`, and `y` is initially `0`. The `if` statement checks if `x` is greater than `0`. Since it is true, the code within the first block is executed, resulting in `y` being assigned the value of `x + 10`. Subsequently, the `while` statement repeats the code block as long as `y` is greater than `0`, printing the value of `y` and decrementing it by `1` each time.

## Conclusion

Control flow statements in the SHIP Programming Language allow you to make decisions and repeat sections of code based on conditions. By using `if`, `if-else`, and `while` statements, you can control the execution flow and create dynamic behavior in your programs.

# Chapter 6: Structs

In the SHIP Programming Language, structs provide a way to define custom data types with multiple properties. A struct encapsulates related data into a single unit, allowing for better organization and abstraction. This chapter explains the syntax and usage of structs in SHIP.

## Struct Definition

To define a struct in SHIP, you use the `struct` keyword followed by an identifier for the struct's name. After the name, you specify the properties of the struct within a pair of curly braces. Each property is defined with a type followed by an identifier. The syntax for struct definition is as follows:

```
struct <name> {
  <type> <property1>;
  <type> <property2>;
  // ...
}
```

Here, `<name>` represents the name of the struct, `<property1>`, `<property2>`, and so on represent the properties of the struct, and `<type>` represents the data type of each property.

For example, let's define a struct named `Person` with two properties, `name` of type `string` and `age` of type `number`:

```
struct Person {
  string name;
  number age;
}
```

## Struct Usage

Once you have defined a struct, you can create instances of it to store data. To create an instance of a struct, you use the struct's name followed by the assignment operator (`=`) and the keyword `new`. The syntax for creating a struct instance is as follows:

```
<structName> <instanceName> = new <structName>();
```

Here, `<structName>` is the name of the struct, and `<instanceName>` is the name you choose for the instance.

For example, to create an instance of the `Person` struct named `person1`, you would write:

```
Person person1 = new Person();
```

Once you have an instance, you can access its properties using the dot (`.`) operator. The syntax for accessing struct properties is as follows:

```
<instanceName>.<propertyName>
```

For example, to access the `name` property of `person1`, you would write:

```
person1.name
```

## Example

Consider the following example code snippet that demonstrates the usage of structs:

```SHIP
struct Point {
  number x;
  number y;
}

Point p1 = new Point();
p1.x = 2;
p1.y = 5;

output p1.x;
output p1.y;
```

In this example, we define a struct named `Point` with two properties, `x` and `y`, both of type `number`. We create an instance of the struct named `p1` and assign values to its `x` and `y` properties. Finally, we output the values of `p1.x` and `p1.y`.

## Conclusion

Structs in the SHIP Programming Language allow you to define custom data types with multiple properties. By encapsulating related data into a single unit, structs provide better organization and abstraction. You can create instances of structs and access their properties to work with structured data in your programs.

Chapter 7: Input and Output
In the SHIP Programming Language, input and output operations are essential for interacting with the user and displaying results. This chapter explains how to use the input and output statements to handle input and output operations in SHIP.

Input Statement
The input statement allows you to read input from the user and store it in variables. It is used to prompt the user for values and assign those values to variables. The syntax for the input statement is as follows:

php
Copy code
input <variable1>, <variable2>, ...
Here, <variable1>, <variable2>, and so on represent the variables in which the input values will be stored.

For example, to read two input values and store them in variables x and y, you would write:

css
Copy code
input x, y;
Output Statement
The output statement allows you to display output to the user or to the console. It is used to print values or messages. The syntax for the output statement is as follows:

php
Copy code
output <expression1>, <expression2>, ...
Here, <expression1>, <expression2>, and so on represent the expressions or variables that will be displayed.

For example, to output the value of a variable result, you would write:

lua
Copy code
output result;
You can also output multiple expressions or variables separated by commas:

lua
Copy code
output "The result is:", result;
In this case, the string "The result is:" followed by the value of the variable result will be displayed.

Example
Consider the following example code snippet that demonstrates the usage of input and output statements:

SHIP
Copy code
number x, y, sum;

output "Enter the first number: ";
input x;

output "Enter the second number: ";
input y;

sum = x + y;

output "The sum of ", x, " and ", y, " is ", sum;
In this example, we prompt the user to enter two numbers using the input statements and store them in variables x and y. We then calculate the sum of x and y and store it in the variable sum. Finally, we output a message along with the input values and the sum using the output statement.

Conclusion
Input and output operations are essential for interacting with users and displaying results. The input statement allows you to read input from the user and store it in variables, while the output statement enables you to display output to the user or the console. By using these statements, you can create programs that interact with users and provide meaningful information.

Chapter 7: Input and Output
In the SHIP Programming Language, input and output operations are essential for interacting with the user and displaying results. This chapter explains how to use the input and output statements to handle input and output operations in SHIP.

Input Statement
The input statement allows you to read input from the user and store it in variables. It is used to prompt the user for values and assign those values to variables. The syntax for the input statement is as follows:

php
Copy code
input <variable1>, <variable2>, ...
Here, <variable1>, <variable2>, and so on represent the variables in which the input values will be stored.

For example, to read two input values and store them in variables x and y, you would write:

css
Copy code
input x, y;
Output Statement
The output statement allows you to display output to the user or to the console. It is used to print values or messages. The syntax for the output statement is as follows:

php
Copy code
output <expression1>, <expression2>, ...
Here, <expression1>, <expression2>, and so on represent the expressions or variables that will be displayed.

For example, to output the value of a variable result, you would write:

lua
Copy code
output result;
You can also output multiple expressions or variables separated by commas:

lua
Copy code
output "The result is:", result;
In this case, the string "The result is:" followed by the value of the variable result will be displayed.

Example
Consider the following example code snippet that demonstrates the usage of input and output statements:

SHIP
Copy code
number x, y, sum;

output "Enter the first number: ";
input x;

output "Enter the second number: ";
input y;

sum = x + y;

output "The sum of ", x, " and ", y, " is ", sum;
In this example, we prompt the user to enter two numbers using the input statements and store them in variables x and y. We then calculate the sum of x and y and store it in the variable sum. Finally, we output a message along with the input values and the sum using the output statement.

Conclusion
Input and output operations are essential for interacting with users and displaying results. The input statement allows you to read input from the user and store it in variables, while the output statement enables you to display output to the user or the console. By using these statements, you can create programs that interact with users and provide meaningful information.

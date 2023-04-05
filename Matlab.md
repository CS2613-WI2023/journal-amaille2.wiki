## Syntax and Semantics

***

### Variables

Matlab is an interpreted environment, given a command, Matlab executes it right away. Ex:

`2 + 2`

once executed:

`ans = 4`

you can assign that operation to a variable:

`sum = 2 + 2`

the output would be:
`sum = 4`

These variables' types do not need to be defined as Matlab interprets them.

Adding comments is done by `%` at the beginning of the line.

Semicolon acts differently in Matlab. They are not necessary but if left out, the result of that line will be output. To not have the line be output, add a semicolon.

### Operators

* `+` addition
* `-` subtraction
* `*` multiplication
* `.*` array multiplication
* `^` exponential
* `.^` array exponential
* `\` left-division
* `/` right-division
* `.\` array left-division
* `./` array right-division

### Data types

The main Matlab data types are:

int, double, string, array, matrix. There are many more niche types.

### Other

if statements are written like this:

```Matlab
if()
   ...
elseif()
   ...
else
   ...
end
```
Notice how the end of the statement is determined by `end` and not by indentation or brackets.
Matlab also supports switch statements.

Similarly for loops:

```Matlab
while <expression>
   <statements>
end

for index = values
   <statements>
end
```

commonly used in Matlab is a matrix:

```Matlab
M = [ 1 2 3 4 5; 2 3 4 5 6; 3 4 5 6 7; 4 5 6 7 8]
```

rows separated by semicolons, columns by spaces.

Matlab supports great Matrix manipulation:

```Matlab
M(m,n)
//m specifies the row and n specifies the column.

M(:,n)
//all rows in the n column

M(1:3, 2:3)
//This will return a matrix that contains rows 1-3 and columns 2-3 from the matrix M
```

Arrays can be defined like so:

```Matlab
A = [1, 2, 3, 4, 5]
```

Functions are defined like:

```Matlab
function result = findSum(x, y)
    result = x + y
end
```


***

## Data Structures and Libraries

### Data Structures
Arrays: Arrays are a fundamental data structure in MatLab, and they can hold various types of data, including numeric, logical, and character data. They can be one-dimensional, two-dimensional, or multi-dimensional.

Structures: Structures are collections of data that can have different data types, including other structures, cells, and arrays. They are useful for storing and organizing complex data.

Cell arrays: Cell arrays are another type of data structure that can hold data of various types, including other cells, structures, and arrays. They are useful for storing data that is not of a uniform type.

Matrix: A matrix is a two-dimensional array of numbers or other data types, organized in rows and columns. Matrices are fundamental data structures in MatLab and are used extensively in various ways.

### Libraries

MatLab comes with a wide range of built-in functions and libraries that provide support for various mathematical, scientific, and engineering applications. Some of the most commonly used libraries in MatLab include:

 - Signal Processing Toolbox: This library provides tools for analyzing and processing signals, such as filtering, Fourier analysis, and signal generation.

 - Image Processing Toolbox: This library provides tools for analyzing, processing, and manipulating digital images, such as image filtering, edge detection, and image segmentation.

 - Optimization Toolbox: This library provides tools for solving optimization problems, such as linear and nonlinear programming, constrained and unconstrained optimization, and global optimization.

 - Statistics and Machine Learning Toolbox: This library provides tools for analyzing and modeling data, such as hypothesis testing, regression analysis, and clustering.

There are many more libraries in toolboxes for a wide range of applications.

## Supported Paradigms

MatLab is a powerful and versatile programming language and environment, commonly used in various scientific, engineering, and mathematical applications.

It supports Object Oriented Programming. MatLab supports class definitions, inheritance, and polymorphism, allowing users to create complex object hierarchies and reuse code. With that, purely functional programming is possible, but not forced.

Matlab is not purely logical but supports logical variables. Matlab is also not purely procedural but that can be achieved if the user wants to.

Matlab is pass by value.

## Under The Hood

Scripting and programming in matlab are both used as it supports both methods.

MatLab is an interpreted language, meaning that each line of code is executed as it is encountered by the interpreter, rather than being compiled into machine code beforehand.

However, MatLab also includes a Just-In-Time (JIT) compilation feature, which can dynamically compile frequently used code to machine code to improve performance.

MatLab code can be packaged into a standalone executable using the MatLab Compiler. The MatLab Compiler converts the MatLab code into a binary executable, which can be run on the appropriate operating system.

MatLab code can also be integrated with other programming languages through the use of MatLab Engine API. This allows MatLab code to be called from other programming languages, such as C/C++, Python, and Java.

MatLab manages this memory using a garbage collector that automatically frees up unused memory. MatLab also supports manual memory management through the use of memory management functions, such as "malloc" and "free", which allow users to allocate and free memory manually, but this is not necessary. Matlab also provides tools for managing memory and identifying memory leaks.

MatLab supports a range of hardware protocols and interfaces, including USB, Ethernet, Wi-Fi, Bluetooth, and serial communication. MatLab also supports a range of industry-standard hardware interfaces, such as I2C, SPI, and CAN.



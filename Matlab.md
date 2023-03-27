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
if
   ...
elseif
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





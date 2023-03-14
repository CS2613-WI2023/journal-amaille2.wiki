# Racket

***

## Syntax and Semantics

### Expressions

Expressions can be just a value, such as a number or a string.

Some simple expressions:
```JavaScript 
42
-3243
5/10
5.234
"Hello World"
```
An expression can also be the application of a pre-defined function (one provided by the Racket language) to a number of argument expressions:

```JavaScript
> (max 3 4 9.2 1/3 -3)
9.2
```
parentheses are not used to specify order of operations. Do not add extra parentheses; they are likely to change the meaning of an expression.

In Racket you can define by binding a name/identifier to a value/expression or create a user-defined function.

```JavaScript
(define x 3)
//defines x = 3

(define y (+ x 1))
//defines y that takes x and adds 1 to it

(define (sum-of-nums x y)
    (+ x y))
//make your own function that takes 2 parameters and sums them

//Call the function:

>(sum-of-nums 10 5)
15
```

### Datatypes

```JavaScript
Boolean
true: #t
false: #f
> (= 2 (+ 1 1))
#t

Numbers
inexact and exact
2
-3
3.245
1/3

Characters
Unicode value
> (integer->char 65)
#\A
> #\A
#\A
> (display #\A)
A

Strings
"Apple"
> (display "something \"quoted\"")
something "quoted"

Pairs
A pair joins two arbitrary values. The cons procedure constructs pairs, and the car and cdr procedures extract the first and second elements of the pair, respectively.

> (cons 1 2)
'(1 . 2)
> (car (cons 1 2))
1
> (cdr (cons 1 2))
2

List
list of values
> (list 1 2 3 4)
'(1 2 3 4)
```

***

## Data Structures and Libraries


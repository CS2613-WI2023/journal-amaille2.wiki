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

(set! x 4)
//changes the value of x

(let ...)
//is used for local binding

(define y (+ x 1))
//defines y that takes x and adds 1 to it

(define (sum-of-nums x y)
    (+ x y))
//make your own function that takes 2 parameters and sums them

Arithmetic Operations:
(+ x y) //addition
(- x y) //substraction
(* x y) //multiplication
(/ x y) //division
(modulo x y) //modulus

Conditions:
(if(...) (then) (else))
ex:
> (if (positive? -1) (#t) (#f))
#f
> (cond
   [(positive? -5) (error "doesn't get here")]
   [(zero? -5) (error "doesn't get here, either")]
   [(positive? 5) 'here])
'here

//Call the function:

>(sum-of-nums 10 5)
15
```

***

## Data Structures and Libraries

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


Hash tables:
explanation from [here](https://beautifulracket.com/explainer/data-structures.html)

A hash table is a mapping of keys to values, which can them­selves be any data type. Hash values can be retrieved with hash-ref: 

```JavaScript
(define ht (hash
            'foo "bar"
            '(1 2 3) expt
            42 #'(start-zombie-apocalypse)))

(hash-ref ht '(1 2 3)) ; #<procedure:expt>
(hash-ref ht 42) ; #<syntax:5:17 (start-zombie-apocalypse)>
(hash-ref ht 'foo) ; "bar"
```
A hash table can be mutable—meaning, values can be added, deleted, or updated

***

## Supported Paradigms

Racket is a functional programming language.

Object oriented programming is supported using the racket/classes library. Inheritence is also possible as part of this library.

Racket is imperative as the data type is not specified when declaring. So you only need/can to use dynamic typing.

***

## Under the Hood

Racket code is compiled into bytecode. 

Racket uses both malloc and allocation functions provided by a garbage collector.


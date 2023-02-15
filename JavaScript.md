# _JavaScript Journal_

***

## _Syntax and Semantics_

### Literals

Numbers can be written with decimals or not: `10.50, 1001`

Strings are written with single or double quotes: `"hello", 'hi'`

### Variables

var, let and const are used to declare variables

var is a global variable if it is declared outside of a function. but its scope is bounded to a function if it is declared within one.

var's can be redeclared

var's are hoisted to the top of their scope and declared with a value of undefined.


let is block bounded (bounded within {})

unlike var, let can't be re-declared. But, it can be updated.

another variable with the same name can be declared as long as it is outside of the other's scope. This is nice because you don't have to worry about re-using a variable name if the variables are outside of each others scope.

Like var, let is hoisted to the top of the scope. But, unlike var, let is not initialized.

const is used to keep constant values.

Like let, const is scope blocked.

unlike let and var, const cannot be re-declared or updated. This is different with objects. An object's properties can be updated but the object itself cannot

similar to let, const variables are hoisted to the top of the scope but are not initialized.

### Operators

Javascript operators consist of `+ - * /`

These operators are used on variables of course. Strings can be concatenated using '+'. `"hello" + " " + "World" = "Hello World"`

Javascript is not a class-based object-oriented language like java is. But, object-oriented programming is still possible.

Classes are written as such:

```
class Person{
    constructor(name, age, address){
        this.name = name;
        this.age = age;
        this.address = address;
    }
}

class Child extends Person{
    constructor(name, age, address, school){
        super(name, age, address);
        this.school = school;
    }
}
```
This also shows how inheritance is done in JS.

You can create an object like this: ``` const person = new Person("andre", 20, "123 joe street");```

***

## Data Structures and Libraries

JavaScript has 8 data types:
String, Number, Bigint, Boolean, Undefined, Null, Symbol, Object

The Object datatype can contain an Object, an array, or a Date

In JavaScript, `let x = 16 + "people"` will give `x = "16people"`. `let x = 15 + 5 + "people"` will give `x = "20people"`. But, `let x = "people" + 15 + 5` gives `x = "people155"` because the first operand is a string, which I found interesting.

JavaScript variables are dynamic which means they can hold different data types. All JavaScript numbers are stored as floating point numbers.

BigInt is a newer data type used to store integer values that are too big to be represented by a normal number. `let x = BigInt("123456789012345678901234567890")`

Booleans can only be `true` and `false`.

Commonly used data structures in JavaScript are Stack, Queue, Linked List, Hash table, and Tree.

JavaScript libraries and frameworks make website and application development easier with wide-ranging features and functionalities.

The most popular javascript libraries are JQuery, React.js, D3.js, underscore.js, and many more.

***

## Supported Paradigms



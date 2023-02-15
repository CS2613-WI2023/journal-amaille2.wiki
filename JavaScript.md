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

Comparison operators are as follows:

`==` means equal to. So given `x=5`, `x==5` returns true, and `x=='5'` returns true as well. 

This is because `==` is not type-sensitive.

`===` is type sensitive. using the same x, `x===5` returns true, and `x==='5'` returns false.

### Classes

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

You can create an object like this:

 ``` const person = new Person("andre", 20, "123 joe street");```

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

### Asynchronous Programming

Asynchronous programming is a technique that enables your program to start a potentially long-running task and still be able to be responsive to other events while that task runs, rather than having to wait until that task has finished.

Using setTimeout(), you can specify a callback function to be executed on time-out.

```
setTimeout(myFunction, 3000);

function myFunction() {
  document.getElementById("demo").innerHTML = "I love You !!";
}
```

Above, the 3000 is milliseconds. So wait 3 seconds and then execute myFunction().

Similarly to setTimeout(), setInterval() allows you to execute a function for each interval that you specify.

from [this link](https://www.w3schools.com/js/js_promise.asp) here is what a JS promise is:

"Producing code" is code that can take some time

"Consuming code" is code that must wait for the result

A Promise is a JavaScript object that links producing code and consuming code

Promise Syntax:

```
let myPromise = new Promise(function(myResolve, myReject) {
// "Producing Code" (May take some time)

  myResolve(); // when successful
  myReject();  // when error
});

// "Consuming Code" (Must wait for a fulfilled Promise)
myPromise.then(
  function(value) { /* code if successful */ },
  function(error) { /* code if some error */ }
);
```

A JavaScript Promise object can be:

Pending

Fulfilled

Rejected

While a Promise object is "pending" (working), the result is undefined.

When a Promise object is "fulfilled", the result is a value.

When a Promise object is "rejected", the result is an error object.

async makes a function return a Promise

await makes a function wait for a Promise

The keyword async before a function makes the function return a promise:

```
async function myFunction() {

  return "Hello";

}
```

The await keyword can only be used inside an async function.

The await keyword makes the function pause the execution and wait for a resolved promise before it continues:

```
async function myDisplay() {
  let myPromise = new Promise(function(resolve) {
    resolve("I love You !!");
  });
  document.getElementById("demo").innerHTML = await myPromise;
}
```

### Functional Programming

Javascript is a functional language that allows code to be written in a series of functions to make code more modular.

### Other

JavaScript is a multi-paridigm language. This means that it supports imperative(procedural) and declaritive(functional). 

JavaScript uses strictly pass by value.

Although, variables that store objects are called object references. The variable references the the attributes of the object in memory.

JS is dynamically typed so all type checks are done at runtime. This allows you to assign a variable to anything without specifying the type.

JS classes only supports single inheritance but there are methods like mixin. Mixin is a class containing methods that can be used by other classes without a need to inherit from it.


## Under-the-Hood

Native JavaScript is a scripting language. Although there are non browser environments like Node.js that are runtime environments.

A JavaScript engine is what is used to compile JavaScript code. Depending on your browser, there are a few different engines. The stages of the JavaScript engine are as follows: Parser, AST, Interpreter produces ByteCode, Profiler, The compiler produces Optimized Code.

JavaScript handles memory management for you. It will automatically allocate memory and frees it when they are not needed. You cannot directly access memory in JS.

JavaScript, HTML, and CSS are very easy to use together. They are essentially made for eachother. JavaScript is used to perform changes to HTML and add functionality to it.
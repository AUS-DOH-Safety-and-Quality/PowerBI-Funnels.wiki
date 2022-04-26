# Programming Paradigms

Speaking (very) generally, there are two main paradigms in the approach to programming: functional and object-oriented. This page aims to provide a brief introduction to the two approaches so that the object-oriented approach used by PowerBI custom visuals will be more accessible.

Note that the focus of this page is on an accessible introduction, rather than exact technical accuracy.

## Functional Programming

The functional programming paradigm will be naturally familiar to users coming from languages like R. This paradigm approaches programming as the sequential application of functions to variables, using Typescript as an example:

```ts
function addOne(x: number): number {
  return x + 1;
}
let a: number = 1.0;
let b: number = addOne(a);  // b is now equal to 2
```

The above program passes a variable (`a`) to a function (`addOne`) to return a new variable (`b`). 

A key concept in functional programming is the idea of "no side-effects". This means that when a function is called, whatever happens inside that function should have no impact on the variables/environment outside of the function. An example of a function with side-effects would be if we modified the `addOne` function like so:

```ts
function addOne(x: number): number {
  a = 5;
  return x + 1;
}
let a: number = 1.0;
let b: number = addOne(a);  // b is now equal to 2 AND a is now equal to 5
```

The `addOne` function is now modifying a variable that is outside of itself. Functions with side-effects are generally discouraged, because there can be unintended impacts from calling a particular function if the programmer is not careful. As an example, consider what happens if the `addOne` function is called twice:

```ts
function addOne(x: number): number {
  a = 5;
  return x + 1;
}
let a: number = 1.0;
let b: number = addOne(a);
let c: number = addOne(a); // b = 2 BUT c = 6
```

Because the first call to `addOne(a)` had overwritten the global value of `a`, the second call returns a completely different value to the first. 

Note that there are many other facets of functional programming, see this web page for a more thorough coverage: https://www.educative.io/blog/what-is-functional-programming-python-js-java

## Object-Oriented Programming (OOP)

Where functional programming uses standalone functions which depend only the variables passed to them, OOP uses 'objects' which are collections of functions and variables which can depend on each other.

You can think of these objects as essentially being separate environments to operate in. The variables and functions in one object can access and modify each other, but they cannot modify the variables/functions of another object unless specifically directed to.

### Object-Oriented Programming in Typescript

OOP is implemented in Typescript using a `class`. First, we need to define the class:

```ts
class myObjectType {

}
```

This defines a new (empty) type of object called `myObjectType`. Note that this just defines the name and properties of the object, it doesn't create it. To create a new instance of `myObjectType` we use the `new` keyword:

```ts
let myObj = new myObjectType();
```

Note the newly created object `myObj` is empty, because the object type has not defined any properties.

There are three (main) components of a `class` in Typescript:

 - Members
 - Methods
 - Constructors

#### Members

Class members are the variables (data) that a given object contains. These can be of any type or any combination of types. For example:

```ts
class myObject {
  a: number
  b: string
}
```

We've now defined that any objects of type `myObject` should contain the variables `a` and `b`. We can now create a new object and assign values to those variables:

```ts
let myObj = new myObject();
myObj.a = 1.0;
myObj.b = "input";
```

This has now created a new object and updated the variables within it.

#### Methods

Class methods are functions which are contained by the object:

```ts
class myObject {
  a: number
  b: string
  
  fun1(x: number): number {
    return x + 1;
  }
}
```

These can be used like regular functions, but we have to specify that the implementation exists within the specific object:

```ts
let myObj = new myObject();
myObj.a = 1.0;
myObj.b = "input";

let c: number = myObj.fun1(1.0); // c is now equal to 2
```

These methods can also be defined to access the members of the class:
```ts
class myObject {
  a: number
  b: string
  
  addToA(x: number): number {
    return x + this.a;
  }
}
```

```ts
let myObj = new myObject();
myObj.a = 2.0;
myObj.b = "input";

let c: number = myObj.addToA(1.0); // c is now equal to 3
```

The `this.` prefix specifies that the item of interest (`a`) is defined within the current class. This can be used to access both members and other methods, for example:

```ts
class myObject {
  a: number
  b: string

  squareA(): number {
    return this.a * this.a
  }
  
  addToASquared(x: number): number {
    return x + this.squareA();
  }
}
```

Now when `addToASquared()` is called, it will then access the other method `squareA` to retrieve and square `a`:

```ts
let myObj = new myObject();
myObj.a = 2.0;
myObj.b = "input";

let c: number = myObj.addToASquared(1.0); // c is now equal to 5
```

These methods can also update the stored values in the object:

```ts
class myObject {
  a: number
  b: string

  squareA(): number {
    return this.a * this.a
  }
  
  addToASquared(x: number): number {
    return x + this.squareA();
  }

  // 'void' return type specifies that
  // no values should be returned
  appendToB(x: string): void {
    // Javascript uses the '+' operator
    // to join strings
    this.b = this.b + x;
  }
}
```

```ts
let myObj = new myObject();
myObj.b = "input";

myObj.appendToB(" data");
console.log(myObj.b) // returns "input data"
```

#### Constructors

The final component to cover is the constructor. This determines how the members (variables) of the class are initialised when a new object is created. 

In previous examples, when creating a new object using `new myObject()`, the members of the resulting object have no values (i.e., `a` and `b` are empty). By defining a constructor of the class, we can specify how the members should be initialised:

```ts
class myObject {
  a: number
  b: string

  squareA(): number {
    return this.a * this.a
  }
  
  addToASquared(x: number): number {
    return x + this.squareA();
  }

  // 'void' return type specifies that
  // no values should be returned
  appendToB(x: string): void {
    // Javascript uses the '+' operator
    // to join strings
    this.b = this.b + x;
  }

  constructor() {
    this.a = 2.0;
    this.b = "input";
  }
}
```

And now these values will be set when the object is first created:
```ts
let myObj = new myObject();

console.log(myObj.a) // prints 2
console.log(myObj.b) // prints "input"
```

Rather than always initialising the object members to these same values, we can instead specify that the constructor takes arguments that should be used to initialise the members:

```ts
class myObject {
  a: number
  b: string

  squareA(): number {
    return this.a * this.a
  }
  
  addToASquared(x: number): number {
    return x + this.squareA();
  }

  // 'void' return type specifies that
  // no values should be returned
  appendToB(x: string): void {
    // Javascript uses the '+' operator
    // to join strings
    this.b = this.b + x;
  }

  constructor(a_arg: number, b_arg: string) {
    this.a = a_arg;
    this.b = b_arg;
  }
}
```

Now we can create the object and specify what values its members should be initialised to:

```ts
let myObj = new myObject(2, "input");

console.log(myObj.a) // prints 2
console.log(myObj.b) // prints "input"
```
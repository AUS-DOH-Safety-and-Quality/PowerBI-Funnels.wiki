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

Note that there are many other facets of functional programming, see this web page for a more thorough coverage.

## Object-Oriented Programming


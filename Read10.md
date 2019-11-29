# The Call Stack and Debugging

## Call stack
- **call stack:** is a mechanism for an interpreter to keep track of its place in a script that calls multiple functions.

- see the example 
``` 
function greeting() {
   sayHi();
}

function sayHi() {
   return "Hi!";
}

greeting();

``` 
- the hole code will be ignored until it reaches the invoke line `greeting()`, it will go to the stack then the function itself will call another function, so the stack will has the first function `greeting` and the second one `sayHi`, after it finished with the second `sayHi` it will return to the first one `greeting`.

## Understanding the JavaScript call stack

- The key takeaways from the call stack are:

1. It is single-threaded. Meaning it can only do one thing at a time.
2. Code execution is synchronous.
3. A function invocation creates a stack frame that occupies a temporary memory.
4. It works as a LIFO — Last In, First Out data structure.

## JavaScript error messages && debugging

- **Types of error messages:**

1. Reference errors
1. Syntax errors
1. Type errors

- **Debugging:**

To debug your JS code, the easiest and maybe the most common way its to simply console.log() the variables you want to check.

# [See Read08 on wiki](https://github.com/ibrahim-hikari/amman-301d1/wiki/Read10)
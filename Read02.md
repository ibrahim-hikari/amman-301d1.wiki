# JQuery
- **JQuery**: is a javascript library helps you to write less code to do more, using pure java script will achieve the goal but jquery will make it simpler.

` $(selector).method(parameter) `

- This is the basic form of jquery code 
- First finding the element by typing the selector, the good part is the selector we use in jquery is the same that we use is CSS.
- Then you can do whatever you want with this selector by using jquery's methods, the link below will show you these methods and what you can do with them:
[JQuery cheat sheet](https://oscarotero.com/jquery/)

- With Jquery:
1. You can choose either single or multiple element.
1. Also you can set and get data, by using ` .html() ` method.
1. It stores references to elements once you type ` $ `
1. No more loop, this ` .each() ` method will do it for you.
1. The ability to write a chain of method using one selector.
1. This will reload the page before the script
```
$(document).ready(function(){
  // your code 
});
```
**OR**
```
$(function(){
  // your code 
}); 
```
#### Examples of Jquery's methods:
1. ` .text() `: used to return the content of an element or to change it.
1. `.remove()`: will remove all of the elements that lie in the selector(s).
1. `.before()` & `.after()`: used to insert content before and after the selected element(s).
1. `.prepend()` & `.append()`: used to insert content before and after tje content of the selected element(s).

#### How to include JQuery into my code?
- Type this code just before the closing tag of the body :
 
`<script src="https://code.jquery.com/jquery-3.4.1.js"></script> `

- this is the ideal location for the jquery script as it is not blocking other things from downloading, & the DOM has already loaded.

# Pair programming :

- Pair programming in short is two persons work on the same code, this will help to get a better, easier, and faster code working, the way to use pair coding is one of the pair should be the driver and the other will be the navigator; the driver do the coding and the navigator tell him/her what and how to do.

- The pair programming will help you improve your social skills and the communication one, it also will give you an access to another source of information, and that is human experiences

## [See Read02 on wiki](https://github.com/ibrahim-hikari/amman-301d1/wiki/Read02)
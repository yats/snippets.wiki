# String and Arrays

## Strings are immutable 

Meaning that once they are created they will cannot be changed. 
This function for example will have not effect 

```javascript
function capitalize(string) {
  string[0].toUpperCase() + string.slice(1);
}
```

rather, you have to return a new string like that : 

```javascript
function capitalize (string) {
  return string[0].toUpperCase() + string.slice(1)
}
```

or even better with ES6

```javascript
const capitalize = ([firstLetter, ...restOfWord]) =>
  firstLetter.toUpperCase() + restOfWord.join('')
```

## Are strings arrays in javascript ? 

Well, not quite.  They look and act a little bit like arrays, but they’re missing a few of the useful methods.

```javascript
var foo = "abcdef";
foo[1]
=> "b"
foo.length
=> 6
foo.reverse()  // error, no method 'reverse'
```

Notice that, when indexing, it returns a one-character string, not a single character. This is because there’s no character type in JavaScript.
To work around the strings-are-not-arrays thing, strings can be converted to arrays with `split()`, manipulated as an array, and restored with `join()`.

```javascript
foo.split('').reverse().join('')
=> "fedcba"
```

Pay very close attention to those two function `split()` and `join()` because they are very useful. 

## Useful Array functions 
### 

# JavaScript ES6 features
https://2ality.com/2015/07/favorite-es6-features.html

## ... Spread and Rest operators
https://dev.to/sagar/three-dots---in-javascript-26ci

_... can be used in function parameters_ as the last argument. 
This last argument will be a javascript array containing all the remaining arguments.
 
```javascript
function myFunc(a, b, ...args) {
 console.log(a); // 22
 console.log(b); // 98
 console.log(args); // [43, 3, 26]
};
myFunc(22, 98, 43, 3, 26);
```

The spread operator on the other side can be used to spread an array values into places where they can fit. 
```javascript
const featured = ['Deep Dish', 'Pepperoni', 'Hawaiian'];
const specialty = ['Meatzza', 'Spicy Mama', 'Margherita'];

const pizzas = [...featured, 'veg pizza', ...specialty];

console.log(pizzas); // 'Deep Dish', 'Pepperoni', 'Hawaiian', 'veg pizza', 'Meatzza', 'Spicy Mama', 'Margherita'
```

## const and let
## arrow functions

# Miscellaneous
## null, empty, Nan ...
## == and === 

# Understanding sonarlint and eslint rules 

# Resources 


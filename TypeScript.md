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
### Filter

Takes a predicate and returns an Array of all matching items.

```javascript
const numbers = [1, 2, 3, 4, 5]`
const isEven = number => number % 2 === 0`
const isLessThanZero = number => number < 0`
numbers.filter(isEven) //=> [2, 4]`
numbers.filter(isLessThanZero) //=> []`
```

### Find

Takes a predicate and returns an Array of all matching items.

```javascript
const numbers = [1, 2, 3, 4, 5]
const isEven = number => number % 2 === 0
const isLessThanZero = number => number < 0
numbers.find(isEven) //=> 2
numbers.find(isLessThanZero) //=> undefined
```

### Returns boolean if it exists (includes/every/some)

**.includes**
takes an item and returns true if all items match.

```javascript
const numbers = [1, 2, 3, 4, 5]
numbers.includes(2) //=> true
numbers.includes(9) //=> false
```

**.every**

takes a predicate and returns true if all items match.

```javascript
const numbers = [1, 2, 3, 4, 5]
const isEven = number => number % 2 === 0
const isGreaterThanZero = number => number > 0
numbers.every(isEven) //=> false
numbers.every(isGreaterThanZero) //=> true
```

**.some**

takes a predicate and returns true if at least one items matches.

```javascript
const numbers = [1, 2, 3, 4, 5]
const isEven = number => number % 2 === 0
const isLessThanThanZero = number => number < 0
numbers.some(isEven) //=> true
numbers.some(isLessThanThanZero) //=> false
```

### Map 

Applies a function to every item in an array and return the new modified array

```javascript
const array = [1,2,3,4,5];
const modifiedArray = array.map(Math.sqrt)
console.log(modifiedArray);
```

### Reduce

My understanding is that reduce takes an array and reduce it into a single value by applying a recursive function 

```javascript
/* this is our initial value i.e. the starting point*/
const initialValue = 0;

/* numbers array */
const numbers = [5, 10, 15];

/* reducer method that takes in the accumulator and next item */
const reducer = (accumulator, item) => {
  return accumulator + item;
};

/* we give the reduce method our reducer function
  and our initial value */
const total = numbers.reduce(reducer, initialValue)
```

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

## const and let (Var ruled before as King but was overthrown)

![](https://www.google.com/url?sa=i&url=https%3A%2F%2Ffullstackfeed.com%2Fpart-2-var-vs-const-vs-let-modern-es6-javascript%2F&psig=AOvVaw1M3Qa9cGXOd2ZptSYV3cn2&ust=1599776164618000&source=images&cd=vfe&ved=0CAIQjRxqFwoTCOC5r-qM3esCFQAAAAAdAAAAABAD)


`var` is globaly scoped where as `let` is block scoped and it is preferred over `var`. 
**Since ES6 it is recommanded that we only use const and let declarations**. 

Here are the main differences between let, var and const 

* var declarations are globally scoped or function scoped while let and const are block scoped : Meaning that this will not work with let but will do with var 

```javascript
let number = 35;
function test(){
  console.log(number+1);
}

> test() // ReferenceError : letValue is not defined
```


* var variables can be updated and re-declared within its scope; 
  let variables can be updated but not re-declared; 
  const variables can neither be updated nor re-declared.
* **While var variables are initialized with undefined, let and const variables are not initialized.**
* While var and let can be declared without being initialized, const must be initialized during declaration.

## arrow functions
https://www.sitepoint.com/es6-arrow-functions-new-fat-concise-syntax-

**Basic Syntax with Multiple Parameters (from MDN)**

```javascript
// (param1, param2, paramN) => expression

// ES5
var multiplyES5 = function(x, y) {
  return x * y;
};

// ES6
const multiplyES6 = (x, y) => { return x * y };
```

**Basic Syntax with One Parameter**

```javascript
//ES5
var phraseSplitterEs5 = function phraseSplitter(phrase) {
  return phrase.split(' ');
};

//ES6
const phraseSplitterEs6 = phrase => phrase.split(" ");

console.log(phraseSplitterEs6("ES6 Awesomeness"));  // ["ES6", "Awesomeness"]
```

No Parameters
```javascript
//ES5
var docLogEs5 = function docLog() {
    console.log(document);
};

//ES6
var docLogEs6 = () => { console.log(document); };
docLogEs6(); // #document... <html> ….
```

# Miscellaneous
## null, empty, Nan ...
https://levelup.gitconnected.com/javascript-null-vs-undefined-2acda986f79f

## == and === 

In one word, main difference between "==" and "===" operator is that formerly compares variable by making type correction e.g. if you compare a number with a string with numeric literal, == allows that, but === doesn't allow that, because it not only checks the value but also type of two variable, if two variables are not of the same type "===" return false, while "==" return true. 

# Function 

## Declaring a function 

> Usefule resources : [Toturial](https://www.typescriptlang.org/docs/handbook/functions.html)

There are three ways to declare a function 

**1. Named functions**

```typescript
function add(x, y) {
  return x + y;
}
```
 
**2. Anonymous function**

```typescript
// Anonymous function
let myAdd = function (x, y) {
  return x + y;
};

// or like the example below : There is no need to name the function since it wouldn't be used elsewhere

setTimeout(function () {
  console.log('Second')
}, 0) // Which looks weird, but you shouldn't judge functions by their looks. 

```
 
**3. Arrow function**

They look like an arrow. An addition of the ES6

```Typescript 
// (param1, param2, paramN) => expression

// ES5
var multiplyES5 = function(x, y) {
  return x * y;
};

// ES6
const multiplyES6 = (x, y) => { return x * y };
```

# Understanding sonarlint and eslint rules 

# Resources 


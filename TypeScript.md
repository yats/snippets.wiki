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

## Useful string functions 
## Useful Array functions 

# JavaScript ES6 features
https://2ality.com/2015/07/favorite-es6-features.html

## const and let
## arrow functions

# null, empty, Nan ...

# Resources 


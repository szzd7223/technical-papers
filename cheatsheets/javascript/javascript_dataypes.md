# Datatypes in Javascript
- Javascript data types define what kind of data can a variable hold and how those values behave.
- Data Types are categorized as primitive and non primitive data type. (7 Primitive)
- This diagram gives an overview.
![](image_5.png)

## Primitive Data Types
- Primitive data types represent simple, **immutable** values stored directly in memory.

### 1. Number
- Number data type includes both integres and floating point numbers.
- **Important**: Infinity, -Infinity and NaN is also of type Number.
```javascript
const a = 10;
typeof a // number
```

### 2. String
- String is series of characters.
- Can be single quotes, double quotes, backticks.
```javascript
let s1 = "Hello There";
console.log(s1); 

let s2 = 'Single quotes work fine';
console.log(s2); 

let s3 = `can embed ${s1}`;
console.log(s3);
```

### 3. Boolean
- True or False Value.
```javascript
let b1 = true;
console.log(b1);  

let b2 = false;
console.log(b2);
```

### 4. Null
- Null has its own type.
- It represents "nothing".
```javascript
let age = null;
console.log(age)
```

### 5. Undefined
- A variable that has been declared but not assigned any initial value is automatically assigned undefined.
```javascript
let a;
console.log(a); // undefined
```

### 6. Symbol
- Symbols are unique and immutable values.
- Used as identifiers for object properties.
- They help create unique keys in objects, which prevents conflicts with other properties.
```javascript
let s1 = Symbol("Geeks");
let s2 = Symbol("Geeks");
console.log(s1 == s2); // false
```

### 7. Bigint
- `BigInt` is the primitive data type to represent big numbers which exceed the integer limit of normal `Number` type.
- JavaScript's Number type can safely represent integers up to 253 - 1. This value is available through the Number.MAX_SAFE_INTEGER property. When working with integers larger than this limit, BigInt helps preserve their precision.
```javascript
let b = BigInt("0b1010101001010101001111111111111111");
console.log(b);
```

## Non-Primitive Data Type
- The data types that are derived from primitive data types are known as non-primitive data types. It is also known as derived data types or reference data types.

### 1. Object
- Objects are key-value pairs.
- They are fundamental as nearly everything is an object in js
```javascript
let iphone = {
    type: "Smartphone",
    processor: "A18"
}
console.log(iphone.type) // A18
```

### 2. Arrays
- It is a special kind of object which is used to store an ordered collection of values.
- Values can be of any data type.
```javascript
let a1 = [1, 2, 3, 4, 5];
console.log(a1);

let a2 = [1, "two", { name: "Object" }, [3, 4, 5]];
console.log(a2);
```

### 3. Functions
- A function in JavaScript is a block of reusable code designed to perform a specific task when called.
```javascript
// Defining a function to greet a user
function greet(name) { return "Hello, " + name + "!"; }
// Calling the function
console.log(greet("Ajay"));
```

### 4. Date Object
- It is used to work with Date and Time
```javascript
// Creating a new Date object for the
// current date and time
let currentDate = new Date();

// Displaying the current date and time
console.log(currentDate);
```

### 5. Regular Expression
- A RegExp (Regular Expression) in JavaScript is an object used to define search patterns for matching text in strings.
```javascript
// Creating a regular expression to match the word "hello"
let pattern = /hello/;

// Testing the pattern against a string
// Returns false because "hello" is not present
let result = pattern.test("Hello, world!"); 

console.log(result); // false (because case sensitive)
```

# Pass by Value and Pass by Reference in Javascript

- Understanding how JavaScript passes data into functions and variables depends on whether the data is a **primitive** or a **non-primitive (object/reference)** type.
- Strictly speaking, JavaScript always passes **by value**, but for objects, the value being passed is a **reference (memory address)** to the object.

## Pass by Value (Primitives)
- Applies to **primitive data types**: `Number`, `String`, `Boolean`, `null`, `undefined`, `Symbol`, `BigInt`.
- A **copy** of the actual value is passed to the function or assigned to a new variable.
- Changing the parameter inside the function **does not** affect the original variable outside.

```javascript
let a = 10;
let b = a; // Copies the value 10

b = 20;
console.log(a); // 10 (original is unchanged)
console.log(b); // 20
```

```javascript
function updateNumber(num) {
  num = 99;
  console.log("Inside function:", num); // 99
}

let score = 50;
updateNumber(score);
console.log("Outside function:", score); // 50 (original is unchanged)
```

## Pass by Reference (Non-Primitives / Objects)
- Applies to **non-primitive data types**: `Object`, `Array`, `Function`, `Date`, etc.
- Instead of copying the entire object, JavaScript copies the **reference (pointer)** to the same location in memory.
- Modifying properties or elements inside the function **affects the original object** outside.

```javascript
let user1 = { name: "Alice" };
let user2 = user1; // Copies the reference, both point to the same object

user2.name = "Bob";
console.log(user1.name); // "Bob" (original is modified)
console.log(user2.name); // "Bob"
```

```javascript
function addItem(arr) {
  arr.push(4);
}

let numbers = [1, 2, 3];
addItem(numbers);
console.log(numbers); // [1, 2, 3, 4] (original array is modified)
```

### Important: Reassigning vs Mutating
- **Mutating** the object's properties inside a function changes the original object.
- **Reassigning** the parameter to a brand new object inside the function breaks the link and **does not** change the original variable outside.

```javascript
function replaceObject(obj) {
  obj = { name: "Charlie" }; // Reassigns local parameter to a new object
  console.log("Inside:", obj.name); // "Charlie"
}

let person = { name: "Alice" };
replaceObject(person);
console.log("Outside:", person.name); // "Alice" (original is unchanged)
```

### Avoiding Unintended Mutations
- Use the spread operator (`...`) or `structuredClone()` to create a copy before modifying an object or array.

```javascript
const original = [1, 2, 3];
const copy = [...original]; // Shallow copy

copy.push(4);
console.log(original); // [1, 2, 3]
console.log(copy);     // [1, 2, 3, 4]
```

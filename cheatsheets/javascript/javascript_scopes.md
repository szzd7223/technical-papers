# Scope in Javascript
- Scope in JavaScript defines where a variable can be accessed or used within a program.
- It controls the visibility and lifetime of variables across different parts of the code.

## Global and Local Scope
```javascript
// Declaring a global variable
let x = 10;

function func() {
    
    // Declaring a local variable
    let y = 20;

    // Accessing Local and Global
    // variables
    console.log(x,",", y);
}

func();
```
- Global scope: A global variable refers to a variable that is declared outside any function or block.
- Local Scope: A local variable is a variable declared within a function, making it accessible only inside that function.

## Block and Lexical Scope
- Block Scope: Variables declared with let or const inside `{}` are accessible only within that block, and accessing them before declaration (TDZ) causes a ReferenceError.
```javascript
{
    
    // Var can Accessible inside & outside the block scope 
    var x = 10;
    
    // let , const Accessible only inside the block scope
    const y = 20;
    let z = 30;
    
    console.log(x);
    console.log(y);
    console.log(z);
}

console.log(x);
```

- Lexical Scope: Lexical scope means a function can access variables from the scope in which it was defined. The scope is determined by the code structure, not by where the function is called.
```javascript
function func1() {
    const x = 10;

    function func2() {
        const y = 20;
        console.log(`${x} ${y}`);
    }

    func2();
}

func1();
```

# Let Var and Const

JavaScript provides `let` and `const` to declare variables.

## let
- Used when a variable's value needs to change.
- Block-scoped.
- Cannot be redeclared in the same scope.

```javascript
let age = 25;
age = 26; // Allowed

console.log(age); // 26
```

## const
- Used when a variable should not be reassigned.
- Block-scoped.
- Must be initialized when declared.
- Cannot be redeclared or reassigned.

```javascript
const name = "John";
// name = "Alex"; // Error

console.log(name);
```

## var

- Older way of declaring variables.
- Function-scoped, not block-scoped.
- Can be reassigned.
- Can be redeclared.
- Hoisted and initialized with `undefined`.

### Example

```javascript
var age = 25;
var age = 26; // Redeclaration allowed
age = 27;     // Reassignment allowed

console.log(age); // 27
```

### var vs let vs const

- `var`: Function-scoped, can be redeclared and reassigned.
- `let`: Block-scoped, can be reassigned but not redeclared in the same scope.
- `const`: Block-scoped, cannot be reassigned or redeclared.

**Best Practice:** Avoid `var`. Use `const` by default and `let` when reassignment is needed.

# Why We Should Avoid var

- `var` is function-scoped, which can cause unexpected behavior inside blocks.
- It allows redeclaration, which can accidentally overwrite existing variables.
- It is hoisted and initialized with `undefined`, which can make bugs harder to find.
- Its behavior is less predictable compared to `let` and `const`.

### Example

```javascript
if (true) {
  var age = 25;
}

console.log(age); // 25 (accessible outside the block)
```

Using `let` or `const` prevents this block-scope leakage.

**Best Practice:** Use `const` by default and `let` when reassignment is required.

---

# Why Using Global Variables Is Bad

Global variables are variables accessible from anywhere in a program.

## Problems

- **Naming Conflicts:** Different parts of the program might use the same variable name.
- **Unexpected Changes:** Any part of the program can modify a global variable.
- **Difficult Debugging:** It becomes harder to identify where a variable was changed.
- **Tight Coupling:** Functions become dependent on shared variables, making code harder to reuse.
- **Testing Difficulties:** Functions become harder to test independently.

## Example

```javascript
let score = 0; // Global variable

function increaseScore() {
  score++;
}

function resetScore() {
  score = 0;
}

increaseScore();
console.log(score); // 1

resetScore();
console.log(score); // 0
```

Both functions depend on and modify the same global variable.

## Better Approach

Use local variables and pass values through function parameters.

```javascript
function increaseScore(score) {
  return score + 1;
}

function resetScore() {
  return 0;
}

let score = 0;
score = increaseScore(score);

console.log(score); // 1
```

**Best Practice:** Keep variables inside the smallest possible scope and pass data through function parameters and return values.

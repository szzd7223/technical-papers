# Promises in Javascript

## 1. What is a Promise?
- A **Promise** is an object representing the eventual completion (or failure) of an asynchronous operation and its resulting value.
- Instead of passing a callback *into* a function, the function returns a Promise object that you attach handlers to.

---

## 2. Different States of a Promise
A Promise is always in one of three states:

1. `pending`: Initial state; the async operation has not completed yet.
2. `fulfilled`: The operation completed successfully and produced a result (`resolve(value)`).
3. `rejected`: The operation failed with an error/reason (`reject(error)`).

- Once a Promise is either `fulfilled` or `rejected`, it is considered settled.
- **Important:** A Promise can only settle once; its state and result cannot change afterward.

---

## 3. How to Create a New Promise
- Use the `new Promise((resolve, reject) => { ... })` constructor.
- Call `resolve(value)` when the task succeeds, or `reject(new Error(...))` when it fails.

```javascript
const fetchData = new Promise((resolve, reject) => {
  const success = true;

  setTimeout(() => {
    if (success) {
      resolve({ id: 1, name: "Alice" }); // Moves to fulfilled
    } else {
      reject(new Error("Failed to fetch data")); // Moves to rejected
    }
  }, 1000);
});
```

---

## 4. How to Consume an Existing Promise
- Use `.then()` for the fulfilled value, `.catch()` for errors, and `.finally()` for cleanup.

```javascript
fetchData
  .then((data) => {
    console.log("Success:", data);
  })
  .catch((error) => {
    console.error("Error:", error.message);
  })
  .finally(() => {
    console.log("Done (runs whether fulfilled or rejected).");
  });
```

- You can also consume a Promise using `async` / `await` with `try...catch`:

```javascript
async function loadData() {
  try {
    const data = await fetchData;
    console.log("Success:", data);
  } catch (error) {
    console.error("Error:", error.message);
  }
}
```

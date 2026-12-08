# Promise Chaining & Error Handling

## 1. How to Chain Promises Using `.then()`
- Every `.then()` call returns a new Promise, which allows you to chain asynchronous steps sequentially in a flat, readable pipeline.
- Whatever you `return` from a `.then()` becomes the input to the next `.then()`.
  - If you return a plain value, the next `.then()` receives it immediately.
  - If you return a Promise, the next `.then()` waits for that Promise to settle.

```javascript
getUser(1)
  .then((user) => getOrders(user.id))          // Returns a Promise
  .then((orders) => getOrderDetails(orders[0])) // Returns a Promise
  .then((details) => {
    console.log("Order details:", details);
  });
```

---

## 2. Handling Errors with `.catch()` and `finally`

### `.catch()`
- Catches any rejection or thrown error from the Promise or any preceding `.then()` in the chain.

### `.finally()`
- Always runs at the end of the chain, whether the Promise fulfilled or rejected.
- Takes no arguments and is used for cleanup (e.g., hiding a loading spinner, closing a file/connection).

```javascript
showLoader();

fetchUser()
  .then((user) => fetchProfile(user.id))
  .then((profile) => console.log(profile))
  .catch((err) => console.error("Something failed:", err.message))
  .finally(() => hideLoader());
```

---

## 3. What Happens When an Error is Thrown Inside `.then()`?

### Case A: When there IS a `.catch()`
- Execution immediately skips all remaining `.then()` blocks after the error and jumps straight to the nearest `.catch()`.

```javascript
Promise.resolve(10)
  .then((num) => {
    throw new Error("Invalid step!");
  })
  .then((num) => {
    console.log("This will be SKIPPED");
  })
  .catch((err) => {
    console.error("Caught:", err.message); // Caught: Invalid step!
  });
```

### Case B: When there is NO `.catch()`
- The Promise rejects and creates an Unhandled Promise Rejection (`UnhandledPromiseRejection`).
- In modern Node.js, this crashes the process; in browsers, it logs an uncaught error to the console and leaves the app in a broken state.

```javascript
Promise.resolve(10).then(() => {
  throw new Error("Nobody caught me!");
});
// UnhandledPromiseRejection: Error: Nobody caught me!
```

---

## 4. Why Must `.catch()` Be Placed Towards the End of the Promise Chain?
- A `.catch()` only handles errors from steps above it in the chain.
- Placing `.catch()` at the end acts as a single safety net for the entire chain.
- If you place `.catch()` in the middle, it catches the error and allows the rest of the `.then()` chain below it to continue running (receiving `undefined` unless `.catch()` returns a fallback value).

```javascript
// Placed at the end (Recommended)
step1()
  .then(step2)
  .then(step3)
  .catch((err) => console.error("Handles errors from step1, step2, or step3:", err.message));
```

---

## 5. Consuming Multiple Promises: Chaining vs `Promise.all()`

### By Chaining (Sequential)
- Use when Step 2 depends on the result of Step 1. Total time = sum of all steps.

```javascript
getUser(1)
  .then((user) => getPosts(user.id))
  .then((posts) => console.log(posts));
```

### By `Promise.all()` (Parallel)
- Use when promises are independent of each other. Runs them concurrently; total time = slowest promise.

```javascript
Promise.all([fetchUsers(), fetchPosts(), fetchComments()])
  .then(([users, posts, comments]) => {
    console.log(users, posts, comments);
  })
  .catch((err) => console.error("One of the requests failed:", err.message));
```

---

## 6. How to Do Error Handling & Why It's the Most Important Part
- **How:**
  - Always end every Promise chain with `.catch((err) => ...)`.
  - Always reject/throw `new Error("...")` so you get a proper stack trace.
  - Inside `.catch()`, log the error and either recover with a fallback value or show an error state to the user.
- **Why it's the most important part:**
  - Async operations (network calls, file reads, databases) fail frequently in the real world.
  - Without `.catch()`, failures become silent bugs or unhandled rejections that crash your server or leave users staring at an infinite loading spinner.

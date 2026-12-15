# JavaScript Promise Chaining

## 1. Chaining Promises Using `.then()`

- `.then()` executes when a Promise is fulfilled.
- It receives the resolved value as an argument.
- Every `.then()` returns a new Promise.
- The returned value becomes the next `.then()`'s input.

```javascript
Promise.resolve(10)
    .then(result => {
        return result * 2;
    })
    .then(result => {
        console.log(result); // 20
    });
```

**Remember:** Returning another Promise makes the next `.then()` wait for it to settle.

## 2. Handling Errors Using `.catch()`

- `.catch()` handles rejected Promises.
- It also catches errors thrown inside previous `.then()` callbacks.
- After handling an error, the chain can continue.

```javascript
Promise.resolve(10)
    .then(result => {
        throw new Error("Something went wrong");
    })
    .catch(error => {
        console.log(error.message);
    });
```

## 3. The `.finally()` Block

- `.finally()` executes whether a Promise fulfills or rejects.
- Commonly used for cleanup (e.g. hiding loading indicators).
- Normally preserves the original resolved value or rejection reason.
- Its returned value is ignored unless it throws or returns a rejected Promise.

```javascript
Promise.resolve(10)
    .finally(() => {
        console.log("Finished");
    })
    .then(result => {
        console.log(result); // 10
    });
```

## 4. Error Thrown Inside `.then()` With `.catch()`

- Throwing an error inside `.then()` rejects the Promise returned by it.
- Subsequent success handlers (`.then()`) are skipped.
- Execution moves to the next `.catch()`.

```javascript
Promise.resolve(10)
    .then(result => {
        throw new Error("Failed");
    })
    .then(result => {
        console.log("Skipped");
    })
    .catch(error => {
        console.log(error.message);
    });
```

Output:
```text
Failed
```

## 5. Error Thrown Inside `.then()` Without `.catch()`

- The Promise becomes rejected.
- Subsequent `.then()` success callbacks are skipped.
- Without a rejection handler, the rejection remains unhandled.

```javascript
Promise.resolve(10)
    .then(result => {
        throw new Error("Failed");
    })
    .then(result => {
        console.log("Skipped");
    });
```

The runtime may report an `Uncaught (in promise)` error.

## 6. Why Place `.catch()` Towards the End?

- A `.catch()` can handle errors from all preceding `.then()` callbacks.
- Placing it at the end provides centralized error handling.
- Errors occurring after a `.catch()` need another `.catch()`.

```javascript
Promise.resolve(10)
    .then(result => {
        return result * 2;
    })
    .then(result => {
        throw new Error("Failed");
    })
    .then(result => {
        console.log("Skipped");
    })
    .catch(error => {
        console.log("Caught:", error.message);
    });
```

## Quick Revision

| Method | Purpose |
|---|---|
| `.then()` | Handles fulfilled Promises |
| `.catch()` | Handles rejected Promises |
| `.finally()` | Executes regardless of outcome |

**Important concepts:**
1. Every `.then()` returns a new Promise.
2. Returning a value passes it to the next `.then()`.
3. Throwing an error rejects the returned Promise.
4. Rejections skip success handlers until a rejection handler is found.
5. A successfully handled error allows the chain to continue.
6. `.finally()` normally preserves the original Promise outcome.
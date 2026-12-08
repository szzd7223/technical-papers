# Callbacks: Callback Hell & Inversion of Control

Before Promises existed, asynchronous JavaScript relied heavily on callbacks (functions passed as arguments to run after an async task finishes). This caused two major problems.

---

## 1. What is Callback Hell?
- **Callback Hell** happens when multiple asynchronous operations depend on each other, causing callbacks to be nested deeply inside other callbacks.
- **Problems:**
  - Hard to read and maintain.
  - Error handling must be duplicated at every level.
  - Difficult to debug and reason about control flow.

```javascript
// Callback Hell example
getUser(userId, (err, user) => {
  if (err) return console.error(err);

  getOrders(user.id, (err, orders) => {
    if (err) return console.error(err);

    getOrderDetails(orders[0].id, (err, details) => {
      if (err) return console.error(err);

      sendEmail(details, (err, confirmation) => {
        if (err) return console.error(err);
        console.log("Email sent:", confirmation);
      });
    });
  });
});
```

---

## 2. What is Inversion of Control (IoC) in Callbacks?
- Inversion of Control means you hand over control of when, how, and how many times your callback function is executed to someone else's code (e.g., a third-party library or API).
- You lose control of your own program's execution flow.

### Why is IoC Risky?
When you pass a callback to an external function like `processPayment(order, callback)`, you are trusting it not to:
1. Call your callback too many times (e.g., charging a user's credit card twice).
2. Never call your callback at all.
3. Call it too early or too late.
4. Swallow errors or pass unexpected arguments.

```javascript
// You hand control of chargeCard() to a third-party utility
thirdPartyCheckout(cart, function () {
  chargeCard(); // What if thirdPartyCheckout accidentally calls this twice?
});
```

- How Promises Solve Both Problems:
  - Callback Hell is solved with flat `.then()` chaining.
  - Inversion of Control is solved because a Promise can only settle once (either fulfilled or rejected), and you attach `.then()` / `.catch()` handlers to it instead of giving away your callback.

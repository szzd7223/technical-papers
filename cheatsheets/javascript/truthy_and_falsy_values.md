# Truthy and Falsy Values in Javascript

## Truthy value
- A truthy value is a value that is considered true when encountered in a Boolean context.
- All values are truthy unless they are defined as falsy.
- All values are truthy except false, 0, -0, 0n, "", null, undefined, NaN, and document.all
- Examples of truthy values in JavaScript (which will be coerced to true in boolean contexts, and thus execute the if block):
```javascript
if (true);
if ({});
if ([]);
if (42);
if ("0");
if ("false");
if (new Date());
if (-42);
if (12n);
if (3.14);
if (-3.14);
if (Infinity);
if (-Infinity);
```

## Falsy Value
- A falsy (sometimes written falsey) value is a value that is considered false when encountered in a Boolean context.
- Examples of falsy values in JavaScript (which are coerced to false in Boolean contexts, and thus bypass the if block):
```javascript
if (false) {
  // Not reachable
}

if (null) {
  // Not reachable
}

if (undefined) {
  // Not reachable
}

if (0) {
  // Not reachable
}

if (-0) {
  // Not reachable
}

if (0n) {
  // Not reachable
}

if (NaN) {
  // Not reachable
}

if ("") {
  // Not reachable
}
```

# 🗺️ JavaScript `Array.prototype.map()` — Complete Reference

> **Definition:** The `map()` method creates a **new array** populated with the results of calling a provided function on every element in the calling array.
> It **never mutates** the original array.

---

## 📋 Table of Contents

- [Official Signature](#official-signature)
- [All Parameters](#all-parameters)
- [Return Value](#return-value)
- [All Signature Variations](#all-signature-variations)
- [All Code Examples](#all-code-examples)
- [Return Type Variations](#return-type-variations)
- [Edge Cases](#edge-cases)
- [Tips & Best Practices](#tips--best-practices)
- [Quick Cheat Sheet](#quick-cheat-sheet)

---

## Official Signature

```js
array.map(callbackFn)
array.map(callbackFn, thisArg)
```

### Callback Signature
```js
array.map(function(currentValue, index, array) { ... }, thisArg)
```

---
<a name="all-parameters"></a>
## 📦 All Parameters

| Parameter      | Type       | Required | Description                                          |
|----------------|------------|----------|------------------------------------------------------|
| `currentValue` | `any`      | ✅ Yes   | The current element being processed                 |
| `index`        | `number`   | ❌ No    | The index of the current element (0-based)          |
| `array`        | `array`    | ❌ No    | The original array `map()` was called on            |
| `thisArg`      | `any`      | ❌ No    | Value to use as `this` inside the callback          |

---

<a name="return-value"></a>
## 🔁 Return Value

| Scenario                        | Return Value                                 |
|---------------------------------|----------------------------------------------|
| Normal usage                    | New array of **same length** as original     |
| Callback returns nothing        | New array filled with `undefined`            |
| Called on empty array `[]`      | Empty array `[]`                             |
| Called on sparse array          | Sparse slots are preserved as `empty`        |

> ✅ `map()` **always** returns a **new array**.
> ❌ It **never** modifies the original array.
> ❌ It **never** changes the array length.

---
<a name="all-signature-variations"></a>
##  All Signature Variations

```js
// ── Variation 1: Arrow function — 1 param (most common) ──────────────────────
array.map(value => expression);

// ── Variation 2: Arrow function — 2 params (value + index) ───────────────────
array.map((value, index) => expression);

// ── Variation 3: Arrow function — 3 params (value + index + array) ───────────
array.map((value, index, array) => expression);

// ── Variation 4: Named function reference ────────────────────────────────────
array.map(callbackFn);

// ── Variation 5: Anonymous function — 1 param ────────────────────────────────
array.map(function(value) {
  return expression;
});

// ── Variation 6: Anonymous function — 2 params ───────────────────────────────
array.map(function(value, index) {
  return expression;
});

// ── Variation 7: Anonymous function — 3 params ───────────────────────────────
array.map(function(value, index, array) {
  return expression;
});

// ── Variation 8: With thisArg (sets 'this' inside callback) ──────────────────
array.map(function(value) {
  return this.factor * value;
}, thisArg);

// ── Variation 9: With thisArg + all 3 params ─────────────────────────────────
array.map(function(value, index, array) {
  return this.prefix + value;
}, thisArg);
```

---
<a name="all-code-examples"></a>
## 💻 All Code Examples

### ✅ Example 1 — Basic Transformation (numbers)
```js
const nums = [1, 2, 3, 4, 5];

const doubled = nums.map(x => x * 2);

console.log(doubled); // [2, 4, 6, 8, 10]
console.log(nums);    // [1, 2, 3, 4, 5] ← original unchanged
```
> 🧠 Each element is multiplied by 2. Original array is untouched.

---

### ✅ Example 2 — Returning Strings from Numbers
```js
const nums = [1, 2, 3];

const labels = nums.map(x => `Item ${x}`);

console.log(labels); // ["Item 1", "Item 2", "Item 3"]
```
> 🧠 `map()` can change the **type** of elements — here from `number` to `string`.

---

### ✅ Example 3 — Using `index` Parameter
```js
const fruits = ["apple", "banana", "cherry"];

const indexed = fruits.map((fruit, index) => `${index + 1}. ${fruit}`);

console.log(indexed);
// ["1. apple", "2. banana", "3. cherry"]
```
> 🧠 The second parameter gives you the **position** of each element (0-based, so we add 1).

---

### ✅ Example 4 — Using `array` Parameter
```js
const nums = [10, 20, 30, 40, 50];

// Normalize each value relative to the last element
const normalized = nums.map((x, i, arr) => x / arr[arr.length - 1]);

console.log(normalized); // [0.2, 0.4, 0.6, 0.8, 1]
```
> 🧠 The third parameter gives access to the **entire original array** during each iteration.

---

### ✅ Example 5 — Transforming Array of Objects
```js
const users = [
  { id: 1, firstName: "Alice", lastName: "Smith" },
  { id: 2, firstName: "Bob",   lastName: "Jones" },
  { id: 3, firstName: "Carol", lastName: "White" },
];

const fullNames = users.map(user => `${user.firstName} ${user.lastName}`);

console.log(fullNames); // ["Alice Smith", "Bob Jones", "Carol White"]
```
> 🧠 `map()` is perfect for **extracting** or **reshaping** data from arrays of objects.

---

### ✅ Example 6 — Returning Objects
```js
const prices = [100, 200, 300];

const withTax = prices.map((price, index) => ({
  id: index + 1,
  original: price,
  withTax: price * 1.18,
}));

console.log(withTax);
// [
//   { id: 1, original: 100, withTax: 118 },
//   { id: 2, original: 200, withTax: 236 },
//   { id: 3, original: 300, withTax: 354 },
// ]
```
> ⚠️ When returning an object literal from an arrow function, wrap it in `( )` to avoid `{}` being parsed as a function body.

---

### ✅ Example 7 — Returning Nested Arrays
```js
const nums = [1, 2, 3];

const matrix = nums.map(x => [x, x * 2, x * 3]);

console.log(matrix);
// [[1, 2, 3], [2, 4, 6], [3, 6, 9]]
```
> 🧠 `map()` can return **any type** including arrays, creating a 2D array.

---

### ✅ Example 8 — Using a Named Function
```js
function toUpperCase(word) {
  return word.toUpperCase();
}

const words = ["hello", "world", "js"];
const upper = words.map(toUpperCase);

console.log(upper); // ["HELLO", "WORLD", "JS"]
```
> 🧠 You can pass any **named function** as the callback — no need for an anonymous function.

---

### ✅ Example 9 — Using `thisArg`
```js
const config = { multiplier: 5 };
const nums   = [1, 2, 3, 4];

const result = nums.map(function(x) {
  return x * this.multiplier; // 'this' refers to config
}, config);

console.log(result); // [5, 10, 15, 20]
```
> ⚠️ `thisArg` only works with **regular functions** (`function` keyword).
> Arrow functions **ignore** `thisArg` because they don't have their own `this`.

---

### ✅ Example 10 — Parsing Strings to Numbers
```js
const strNums = ["1", "2", "3", "4"];

const parsed = strNums.map(Number);
// Equivalent to: strNums.map(x => Number(x))

console.log(parsed); // [1, 2, 3, 4]
```
> ⚠️ Be careful passing built-in functions directly — `parseInt` has a **gotcha** (see Edge Cases).

---

### ✅ Example 11 — Chaining with Other Methods
```js
const nums = [1, 2, 3, 4, 5, 6];

const result = nums
  .filter(x => x % 2 === 0)   // [2, 4, 6]
  .map(x => x ** 2)            // [4, 16, 36]
  .map(x => `Value: ${x}`);   // ["Value: 4", "Value: 16", "Value: 36"]

console.log(result);
```
> 🧠 `map()` is chainable. Each `.map()` returns a new array that you can chain further.

---
<a name="return-type-variations"></a>
## 🎨 Return Type Variations

| Callback Returns      | Result Array Contains         | Example                                      |
|-----------------------|-------------------------------|----------------------------------------------|
| `number`              | Numbers                       | `[1,2,3].map(x => x*2)` → `[2,4,6]`         |
| `string`              | Strings                       | `[1,2,3].map(x => \`${x}\`)` → `["1","2","3"]` |
| `boolean`             | Booleans                      | `[1,2,3].map(x => x>1)` → `[false,true,true]` |
| `object`              | Objects                       | `[1,2].map(x => ({v:x}))` → `[{v:1},{v:2}]` |
| `array`               | Nested arrays                 | `[1,2].map(x => [x,x])` → `[[1,1],[2,2]]`   |
| `undefined` (no return) | All `undefined`             | `[1,2].map(x => {x*2})` → `[undefined, undefined]` |

---
<a name="edge-cases"></a>
## ⚠️ Edge Cases

### 🔴 Edge Case 1 — Forgetting `return` in a block body
```js
const nums = [1, 2, 3];

// ❌ Wrong — block body without return
const bad = nums.map(x => { x * 2 });
console.log(bad); // [undefined, undefined, undefined]

// ✅ Correct — expression body (implicit return)
const good = nums.map(x => x * 2);
console.log(good); // [2, 4, 6]
```

---

### 🔴 Edge Case 2 — Passing `parseInt` directly (Classic Gotcha!)
```js
const strNums = ["1", "2", "3", "10"];

// ❌ Wrong — parseInt receives (value, index, array) → index becomes radix!
const bad = strNums.map(parseInt);
console.log(bad); // [1, NaN, NaN, 3] ← Unexpected!

// ✅ Correct — wrap it
const good = strNums.map(x => parseInt(x, 10));
console.log(good); // [1, 2, 3, 10]
```
> 🧠 `parseInt(string, radix)` — when passed to `map`, the **index** becomes the **radix**!

---

### 🔴 Edge Case 3 — Sparse Arrays
```js
const sparse = [1, , , 4]; // slots 1 and 2 are empty

const result = sparse.map(x => x * 2);
console.log(result); // [2, empty × 2, 8]  ← empty slots are preserved
```
> 🧠 `map()` skips empty slots in sparse arrays and preserves them as empty in the result.

---

### 🔴 Edge Case 4 — Empty Array
```js
const empty = [];
const result = empty.map(x => x * 2);
console.log(result); // []
```
> ✅ No error — just returns an empty array.

---

### 🔴 Edge Case 5 — Mutating Original Inside Callback (Avoid!)
```js
const nums = [1, 2, 3];

const result = nums.map((x, i, arr) => {
  arr[i + 1] = 99; // ⚠️ mutating original during map
  return x;
});

console.log(result); // [1, 2, 99]  ← unpredictable!
console.log(nums);   // [1, 2, 99]  ← original mutated!
```
> ❌ **Never mutate the original array inside a `map()` callback.**

---

### 🔴 Edge Case 6 — `thisArg` with Arrow Function (Has No Effect)
```js
const config = { factor: 10 };
const nums   = [1, 2, 3];

// ❌ Arrow function ignores thisArg
const result = nums.map(x => x * this.factor, config);
console.log(result); // [NaN, NaN, NaN] ← 'this' is not config

// ✅ Use regular function
const correct = nums.map(function(x) { return x * this.factor; }, config);
console.log(correct); // [10, 20, 30]
```

---
<a name="tips--best-practices"></a>
## 💡 Tips & Best Practices

| Tip | Description |
|-----|-------------|
| ✅ Always return a value | Every code path in callback should return something |
| ✅ Use arrow functions | Cleaner syntax for simple transformations |
| ✅ Prefer `map` over `for` loops | More expressive and functional |
| ✅ Chain with `filter`/`reduce` | Powerful data pipelines |
| ❌ Don't use for side effects | Use `forEach` if you don't need the result array |
| ❌ Don't mutate inside callback | Keep callbacks pure |
| ❌ Don't pass multi-param built-ins | Wrap `parseInt`, `parseFloat` etc. in arrow functions |
| ⚠️ `thisArg` needs regular function | Arrow functions don't bind `this` |

---
<a name="quick-cheat-sheet"></a>
## 📌 Quick Cheat Sheet

```js
// ── SIMPLEST ──────────────────────────────────────────────────────────────────
[1,2,3].map(x => x * 2);                            // [2, 4, 6]

// ── WITH INDEX ────────────────────────────────────────────────────────────────
[1,2,3].map((x, i) => `${i}:${x}`);                // ["0:1", "1:2", "2:3"]

// ── WITH INDEX + ARRAY ────────────────────────────────────────────────────────
[1,2,3].map((x, i, arr) => x + arr[0]);            // [2, 3, 4]

// ── RETURNS OBJECT ────────────────────────────────────────────────────────────
[1,2,3].map(x => ({ value: x }));                  // [{value:1}, ...]

// ── NAMED FUNCTION ────────────────────────────────────────────────────────────
[1,2,3].map(String);                               // ["1", "2", "3"]

// ── WITH thisArg ──────────────────────────────────────────────────────────────
[1,2,3].map(function(x){ return x*this.n; }, {n:10}); // [10, 20, 30]

// ── CHAINED ───────────────────────────────────────────────────────────────────
[1,2,3,4].filter(x=>x%2===0).map(x=>x*10);        // [20, 40]
```

---

> 📚 **MDN Reference:** [Array.prototype.map()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/map)
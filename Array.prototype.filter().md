# 🔍 JavaScript `Array.prototype.filter()` — Complete Reference

> **Definition:** The `filter()` method creates a **new array** containing only the elements for which the callback function returns a **truthy** value.
> It **never mutates** the original array.

---

## 📋 Table of Contents

- [Official Signature](#official-signature)
- [All Parameters](#all-parameters)
- [Return Value](#return-value)
- [All Signature Variations](#all-signature-variations)
- [All Code Examples](#all-code-examples)
- [Truthy vs Falsy Reference](#truthy-vs-falsy-reference)
- [Edge Cases](#edge-cases)
- [Tips & Best Practices](#tips--best-practices)
- [Quick Cheat Sheet](#quick-cheat-sheet)

---
<a name="official-signature"></a>
## ✍️ Official Signature

```js
array.filter(callbackFn)
array.filter(callbackFn, thisArg)
```

### Callback Signature
```js
array.filter(function(element, index, array) { ... }, thisArg)
```

---

<a name="all-parameters"></a>
## 📦 All Parameters

| Parameter  | Type     | Required | Description                                              |
|------------|----------|----------|----------------------------------------------------------|
| `element`  | `any`    | ✅ Yes   | The current element being tested                        |
| `index`    | `number` | ❌ No    | The index of the current element (0-based)              |
| `array`    | `array`  | ❌ No    | The original array `filter()` was called on             |
| `thisArg`  | `any`    | ❌ No    | Value to use as `this` inside the callback              |

---

<a name="return-value"></a>
## 🔁 Return Value

| Scenario                          | Return Value                                         |
|-----------------------------------|------------------------------------------------------|
| Some elements pass the test       | New array with **only passing elements**             |
| No elements pass                  | **Empty array** `[]`                                 |
| All elements pass                 | **Shallow copy** of the original array               |
| Called on empty array `[]`        | Empty array `[]`                                     |
| Sparse array                      | Empty slots are **skipped** (not included)           |

> ✅ `filter()` **always** returns a **new array**.
> ✅ Result array length is **≤** original array length.
> ❌ It **never** modifies the original array.

---

<a name="all-signature-variations"></a>
## 🔀 All Signature Variations

```js
// ── Variation 1: Arrow function — 1 param (most common) ──────────────────────
array.filter(element => booleanExpression);

// ── Variation 2: Arrow function — 2 params (element + index) ─────────────────
array.filter((element, index) => booleanExpression);

// ── Variation 3: Arrow function — 3 params (element + index + array) ─────────
array.filter((element, index, array) => booleanExpression);

// ── Variation 4: Named function reference ────────────────────────────────────
array.filter(callbackFn);

// ── Variation 5: Anonymous function — 1 param ────────────────────────────────
array.filter(function(element) {
  return booleanExpression;
});

// ── Variation 6: Anonymous function — 2 params ───────────────────────────────
array.filter(function(element, index) {
  return booleanExpression;
});

// ── Variation 7: Anonymous function — 3 params ───────────────────────────────
array.filter(function(element, index, array) {
  return booleanExpression;
});

// ── Variation 8: With thisArg ────────────────────────────────────────────────
array.filter(function(element) {
  return element > this.threshold;
}, thisArg);

// ── Variation 9: With thisArg + all 3 params ─────────────────────────────────
array.filter(function(element, index, array) {
  return this.check(element, index);
}, thisArg);

// ── Variation 10: Using a built-in as callback ────────────────────────────────
array.filter(Boolean); // removes all falsy values
```

---

<a name="all-code-examples"></a>
## 💻 All Code Examples

### ✅ Example 1 — Filter Numbers by Condition
```js
const nums = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10];

const evens = nums.filter(x => x % 2 === 0);

console.log(evens); // [2, 4, 6, 8, 10]
console.log(nums);  // [1,2,3,...,10] ← original unchanged
```
> 🧠 Only elements where `x % 2 === 0` is `true` are kept.

---

### ✅ Example 2 — Remove Falsy Values with `Boolean`
```js
const mixed = [0, 1, "", "hello", null, undefined, false, true, NaN, 42];

const truthy = mixed.filter(Boolean);

console.log(truthy); // [1, "hello", true, 42]
```
> 🧠 Passing `Boolean` as the callback keeps only **truthy** values — a clean one-liner!

---

### ✅ Example 3 — Filter Strings by Length
```js
const words = ["hi", "hello", "hey", "howdy", "yo"];

const longWords = words.filter(word => word.length > 3);

console.log(longWords); // ["hello", "howdy"]
```

---

### ✅ Example 4 — Filter Objects by Property
```js
const products = [
  { name: "Apple",  price: 1.5,  inStock: true  },
  { name: "Banana", price: 0.5,  inStock: false },
  { name: "Cherry", price: 3.0,  inStock: true  },
  { name: "Date",   price: 5.0,  inStock: false },
];

const available = products.filter(p => p.inStock);

console.log(available);
// [
//   { name: "Apple",  price: 1.5, inStock: true },
//   { name: "Cherry", price: 3.0, inStock: true },
// ]
```
> 🧠 Filtering arrays of objects is one of the most common real-world uses of `filter()`.

---

### ✅ Example 5 — Using `index` Parameter
```js
const letters = ["a", "b", "c", "d", "e", "f"];

// Keep only elements at even indices (0, 2, 4)
const evenIndexed = letters.filter((letter, index) => index % 2 === 0);

console.log(evenIndexed); // ["a", "c", "e"]
```

---

### ✅ Example 6 — Remove Duplicates Using `array` Parameter
```js
const nums = [1, 2, 2, 3, 4, 4, 4, 5];

// Keep only the first occurrence of each value
const unique = nums.filter((x, index, arr) => arr.indexOf(x) === index);

console.log(unique); // [1, 2, 3, 4, 5]
```
> 🧠 `arr.indexOf(x)` returns the **first** index of `x`.
> If `index !== arr.indexOf(x)`, it means it's a **duplicate** — so we exclude it.

---

### ✅ Example 7 — Filter Within a Range
```js
const scores = [15, 42, 78, 90, 55, 30, 66];

const passing = scores.filter(score => score >= 50 && score <= 85);

console.log(passing); // [78, 55, 66]
```

---

### ✅ Example 8 — Using `thisArg`
```js
const thresholds = { min: 10, max: 50 };
const nums = [5, 10, 25, 50, 75, 100];

const inRange = nums.filter(function(x) {
  return x >= this.min && x <= this.max;
}, thresholds);

console.log(inRange); // [10, 25, 50]
```
> ⚠️ `thisArg` only works with **regular functions**. Arrow functions ignore it.

---

### ✅ Example 9 — Filter by Search Term
```js
const names = ["Alice", "Bob", "Charlie", "David", "Alicia"];

const searchTerm = "ali";
const results = names.filter(name =>
  name.toLowerCase().includes(searchTerm.toLowerCase())
);

console.log(results); // ["Alice", "Alicia"]
```
> 🧠 Great pattern for **search/autocomplete** functionality.

---

### ✅ Example 10 — Remove Items by Value
```js
const fruits = ["apple", "banana", "cherry", "banana", "date"];

const withoutBanana = fruits.filter(fruit => fruit !== "banana");

console.log(withoutBanana); // ["apple", "cherry", "date"]
```
> 🧠 `filter()` is the idiomatic way to **remove elements** from an array in JavaScript.

---

### ✅ Example 11 — Filter Nested Objects (Deep Check)
```js
const employees = [
  { name: "Alice", skills: ["js", "css", "html"] },
  { name: "Bob",   skills: ["python", "django"]  },
  { name: "Carol", skills: ["js", "react", "ts"] },
];

const jsDevs = employees.filter(emp => emp.skills.includes("js"));

console.log(jsDevs);
// [
//   { name: "Alice", skills: ["js", "css", "html"] },
//   { name: "Carol", skills: ["js", "react", "ts"] },
// ]
```

---

### ✅ Example 12 — Chaining `filter` + `map` + `reduce`
```js
const orders = [
  { item: "Book",   price: 12, shipped: true  },
  { item: "Pen",    price: 2,  shipped: false },
  { item: "Laptop", price: 999, shipped: true },
  { item: "Bag",    price: 45, shipped: false },
];

const totalShippedRevenue = orders
  .filter(o => o.shipped)              // keep only shipped
  .map(o => o.price)                   // extract prices
  .reduce((acc, price) => acc + price, 0); // sum

console.log(totalShippedRevenue); // 1011
```

---

<a name="truthy-vs-falsy-reference"></a>
## ✅ Truthy vs Falsy Reference

| Value           | Falsy? | Kept by `filter(Boolean)`? |
|-----------------|--------|---------------------------|
| `0`             | ✅ Yes  | ❌ No                     |
| `""`            | ✅ Yes  | ❌ No                     |
| `null`          | ✅ Yes  | ❌ No                     |
| `undefined`     | ✅ Yes  | ❌ No                     |
| `false`         | ✅ Yes  | ❌ No                     |
| `NaN`           | ✅ Yes  | ❌ No                     |
| `1`, `-1`       | ❌ No   | ✅ Yes                    |
| `"hello"`       | ❌ No   | ✅ Yes                    |
| `[]`            | ❌ No   | ✅ Yes                    |
| `{}`            | ❌ No   | ✅ Yes                    |

---

<a name="edge-cases"></a>
## ⚠️ Edge Cases

### 🔴 Edge Case 1 — Callback Returns Non-Boolean (Truthy/Falsy)
```js
const nums = [0, 1, 2, null, 3, undefined, 4];

// Callback doesn't have to return a strict boolean — any truthy/falsy works
const result = nums.filter(x => x); // falsy values (0, null, undefined) removed

console.log(result); // [1, 2, 3, 4]
```

---

### 🔴 Edge Case 2 — Empty Array Input
```js
const result = [].filter(x => x > 0);
console.log(result); // []  ← No error, just empty array
```

---

### 🔴 Edge Case 3 — No Elements Pass
```js
const nums = [1, 2, 3];
const result = nums.filter(x => x > 100);
console.log(result); // [] ← empty array, not null/undefined
```

---

### 🔴 Edge Case 4 — Sparse Arrays
```js
const sparse = [1, , , 4, , 6]; // empty slots at indices 1, 2, 4

const result = sparse.filter(x => x > 0);
console.log(result); // [1, 4, 6] ← empty slots are SKIPPED
```
> 🧠 Unlike `map()` which preserves empty slots, `filter()` **removes** them naturally.

---

### 🔴 Edge Case 5 — `thisArg` with Arrow Function (No Effect)
```js
const config = { threshold: 10 };
const nums   = [5, 15, 25];

// ❌ Arrow function ignores thisArg
const bad = nums.filter(x => x > this.threshold, config);
console.log(bad); // [] or unexpected — 'this' is NOT config

// ✅ Regular function
const good = nums.filter(function(x) { return x > this.threshold; }, config);
console.log(good); // [15, 25]
```

---

### 🔴 Edge Case 6 — Mutating Array Inside Callback (Avoid!)
```js
const nums = [1, 2, 3, 4];

const result = nums.filter((x, i, arr) => {
  if (i === 0) arr.push(5); // ⚠️ mutating during filter
  return x % 2 === 0;
});

console.log(result); // [2, 4] — mutation may cause unpredictable behavior
```
> ❌ Never mutate the array inside a `filter()` callback.

---

<a name="tips--best-practices"></a>
## 💡 Tips & Best Practices

| Tip | Description |
|-----|-------------|
| ✅ Use `filter(Boolean)` | Quickest way to remove all falsy values |
| ✅ Use for removing items | `filter(x => x !== target)` is idiomatic |
| ✅ Chain with `map`/`reduce` | Build powerful data pipelines |
| ✅ Use for de-duplication | `filter((x, i, arr) => arr.indexOf(x) === i)` |
| ❌ Don't use for transformation | Use `map()` if you want to change values |
| ❌ Don't mutate inside callback | Keep callbacks pure |
| ⚠️ `thisArg` needs regular function | Arrow functions don't bind `this` |
| ⚠️ Callback should be pure | No side effects inside filter callbacks |

---

<a name="quick-cheat-sheet"></a>
## 📌 Quick Cheat Sheet

```js
// ── SIMPLEST ──────────────────────────────────────────────────────────────────
[1,2,3,4].filter(x => x > 2);                      // [3, 4]

// ── REMOVE FALSY ─────────────────────────────────────────────────────────────
[0,"",null,1,"hi"].filter(Boolean);                // [1, "hi"]

// ── WITH INDEX ────────────────────────────────────────────────────────────────
["a","b","c","d"].filter((x,i) => i % 2 === 0);   // ["a", "c"]

// ── REMOVE DUPLICATES ─────────────────────────────────────────────────────────
[1,1,2,3,3].filter((x,i,a) => a.indexOf(x)===i);  // [1, 2, 3]

// ── FILTER OBJECTS ────────────────────────────────────────────────────────────
[{a:1,ok:true},{a:2,ok:false}].filter(x => x.ok); // [{a:1,ok:true}]

// ── REMOVE A VALUE ────────────────────────────────────────────────────────────
[1,2,3,2,4].filter(x => x !== 2);                 // [1, 3, 4]

// ── WITH thisArg ──────────────────────────────────────────────────────────────
[5,10,15].filter(function(x){ return x>this.n; }, {n:8}); // [10, 15]

// ── CHAINED ───────────────────────────────────────────────────────────────────
[1,2,3,4,5].filter(x=>x%2===0).map(x=>x*10);      // [20, 40]
```

---

> 📚 **MDN Reference:** [Array.prototype.filter()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/filter)
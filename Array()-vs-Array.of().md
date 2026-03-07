# 📘 JavaScript: `Array()` vs `Array.of()`

> A complete guide to understanding the difference between the Array constructor and `Array.of()` static method.

---

## 🔗 Quick Links

<a href="#overview">📌 Overview</a> &nbsp;|&nbsp;
<a href="#return-types">🔁 Return Types</a> &nbsp;|&nbsp;
<a href="#array-constructor">1️⃣ Array Constructor</a> &nbsp;|&nbsp;
<a href="#array-of">2️⃣ Array.of()</a> &nbsp;|&nbsp;
<a href="#comparison">🔥 Side-by-Side Comparison</a> &nbsp;|&nbsp;
<a href="#summary-table">📊 Summary Table</a> &nbsp;|&nbsp;
<a href="#when-to-use">✅ When to Use Which?</a>

---

## <a name="overview"></a>📌 Overview

In JavaScript, both `Array(1, 2, 3)` and `Array.of(1, 2, 3)` are used to create arrays — but they behave **very differently** when a **single numeric argument** is passed.

| Method | Introduced | Behavior with single number |
|---|---|---|
| `Array()` | ES1 | Creates an **empty array** of that length |
| `Array.of()` | ES6 (2015) | Creates an array **with that number as an element** |

---

## <a name="return-types"></a>🔁 Return Types

Both methods return an **`object`** of type **`Array`**.

```js
typeof Array(1, 2, 3)        // "object"
typeof Array.of(1, 2, 3)     // "object"

Array.isArray(Array(1, 2, 3))     // true
Array.isArray(Array.of(1, 2, 3))  // true
```

---

## <a name="array-constructor"></a>1️⃣ `Array(1, 2, 3)` — The Array Constructor

Uses the **built-in Array constructor**. Its behavior **depends on the number of arguments**:

```js
// ✅ Multiple arguments → creates array with those elements
console.log(Array(1, 2, 3));    // Output: [1, 2, 3]

// ⚠️ Single NUMBER argument → creates EMPTY array of that LENGTH
console.log(Array(3));          // Output: [ <3 empty items> ]
console.log(Array(3).length);   // Output: 3
console.log(Array(3)[0]);       // Output: undefined

// ✅ Single NON-NUMBER argument → creates array with that element
console.log(Array("hello"));    // Output: ["hello"]
```

> ⚠️ **The tricky part:** `Array(3)` does NOT give `[3]` — it gives an **empty array of length 3**!

---

## <a name="array-of"></a>2️⃣ `Array.of(1, 2, 3)` — ES6 Static Method

Introduced in **ES6 (ES2015)**. It **always** creates an array from the arguments passed — no special behavior for single numeric arguments.

```js
// ✅ Multiple arguments → creates array with those elements
console.log(Array.of(1, 2, 3));    // Output: [1, 2, 3]

// ✅ Single NUMBER argument → creates array WITH that element
console.log(Array.of(3));          // Output: [3]
console.log(Array.of(3).length);   // Output: 1
console.log(Array.of(3)[0]);       // Output: 3

// ✅ Single NON-NUMBER argument → creates array with that element
console.log(Array.of("hello"));    // Output: ["hello"]
```

> ✅ **Consistent behavior** — always treats arguments as elements.

---

## <a name="comparison"></a>🔥 Side-by-Side Comparison

```js
// --- Multiple Arguments (SAME behavior) ---
console.log(Array(1, 2, 3));       // [1, 2, 3]
console.log(Array.of(1, 2, 3));    // [1, 2, 3]

// --- Single Numeric Argument (DIFFERENT behavior) ---
console.log(Array(5));             // [ <5 empty items> ]  ← length = 5, NO elements
console.log(Array.of(5));          // [5]                  ← length = 1, element = 5

// --- Mixed Types ---
console.log(Array(1, "a", true));       // [1, "a", true]
console.log(Array.of(1, "a", true));    // [1, "a", true]
```

---

## <a name="summary-table"></a>📊 Summary Table

| Expression          | Output                  | Length | Behavior                        |
|---------------------|-------------------------|--------|---------------------------------|
| `Array(1, 2, 3)`    | `[1, 2, 3]`             | `3`    | Normal array                    |
| `Array(3)`          | `[ <3 empty items> ]`   | `3`    | ⚠️ Empty array of length 3     |
| `Array.of(1, 2, 3)` | `[1, 2, 3]`             | `3`    | Normal array                    |
| `Array.of(3)`       | `[3]`                   | `1`    | ✅ Array with element `3`      |

---

## <a name="when-to-use"></a>✅ When to Use Which?

| Use Case | Recommendation |
|---|---|
| Creating array with specific elements | ✅ Prefer `Array.of()` — safe and predictable |
| Creating empty array of a given length | Use `Array(n)` or `new Array(n)` |
| Working with multiple arguments | Both work the same |

> 💡 **Rule of thumb:** Use **`Array.of()`** when you want to safely create an array from values. Use **`Array(n)`** only when you intentionally want to pre-allocate an array of a specific length.

---

<p align="center">
  <a href="#-quick-links">⬆️ Back to Top</a>
</p>
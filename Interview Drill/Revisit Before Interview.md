# 🧠 Senior Frontend – JS + DS/Algo (Rapid Revision)

## 🟨 JavaScript — Mental Models First

### Execution Model

- JS runs **one thing at a time** (single-threaded)
    
- Call Stack → Web APIs → Task Queues → Event Loop
    
- **Microtasks (Promises)** run **before** macrotasks (`setTimeout`)
    

**Mnemonic:**  
👉 _Stack first, then micro, then macro_

---

### Lexical Scope & Closures

- Scope is decided **where function is defined**
    
- Inner functions keep **references**, not copies
    
- Closures = function + lexical environment
    

**Say this confidently:**

> “A function uses the scope where it’s created, not where it’s called.”

---

### Hoisting (Zero Confusion Version)

- `var` → hoisted + initialized `undefined`
    
- `let / const` → hoisted but **TDZ**
    
- Function declarations → fully hoisted
    
- Function expressions → behave like variables
    

---

### `this` Rules (Order Matters)

1. `new` binding
    
2. Explicit (`call`, `apply`, `bind`)
    
3. Implicit (`obj.method()`)
    
4. Default (`window` / `undefined` in strict)
    

**Arrow function:**

- No own `this` → takes from lexical scope
    

---

### Async JS

- `async` always returns a Promise
    
- `await` pauses **only the async function**
    
- Missing `await` = silent bug
    
- Parallel async → `Promise.all`
    

---

### Objects & Arrays

- Primitives → copied by value
    
- Objects/arrays → copied by reference
    
- Shallow copy ≠ deep copy
    
- Prototype chain = property lookup path
    

---

## 🟦 DS / Algo — Patterns Over Code

### Core Patterns

- **Two Pointers** → sorted arrays, pairs
    
- **Sliding Window** → subarrays / substrings
    
- **HashMap** → frequency, lookup, visited
    
- **Recursion** → tree, DFS, divide problems
    

**Golden rule:**  
👉 Pattern first, code second

---

### Time Complexity Anchors

- Array access → `O(1)`
    
- Loop → `O(n)`
    
- Nested loops → `O(n²)`
    
- HashMap get/set → `O(1)` avg
    
- Sort → `O(n log n)`
    

---

### Binary Search Checklist

- Sorted data?
    
- Left/right boundaries clear?
    
- Mid update correct?
    
- Infinite loop avoided?
    

---

### Dynamic Programming (Interview-Safe Explanation)

- DP = **reuse results of subproblems**
    
- Identify:
    
    1. State (`dp[i]`)
        
    2. Transition
        
    3. Base case
        

**One-liner:**

> “`dp[i]` represents the best answer up to index `i`.”

---

## 🟥 Senior Interview Signals

- Talk through approach **before coding**
    
- Ask about constraints & edge cases
    
- Explain tradeoffs
    
- Say complexity **without being asked**
    
- Calm > clever
    

---

## 🟩 If You Freeze

Say this:

> “Let me restate the problem and walk through a small example.”

This buys time and shows seniority.

---

If you want, next we can:

- 🎤 **Mock JS rapid-fire (10 mins)**
    
- 🧩 **DS problem — approach only, no code**
    
- 🔥 **Tricky JS outputs drill**
    

Pick one.
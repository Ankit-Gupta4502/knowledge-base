

Perfect! Let’s make a **comprehensive cheat-sheet** with **all the questions we covered**, your **own explanations**, and the **correct answers**. I’ll organize it for **maximum clarity** so you can use it as a personal interview prep sheet.

---

# 🧙‍♂️ JavaScript + React Wizardry Cheat Sheet (With Your Explanations)

---

## **Level 1: JS Quirky Outputs**

### **Q1 — Array + Object**

```js
console.log([] + []);
console.log([] + {});
console.log({} + []);
```

|Expression|Output|Your Explanation|
|---|---|---|
|`[] + []`|`""`|Empty arrays coerced to empty strings, so concatenation is empty string.|
|`[] + {}`|`"[object Object]"`|`[]` → `""`, `{}` → `"[object Object]"`, concatenation gives `"[object Object]"`.|
|`{}` + `[]`|`0`|`{}` at start of line is treated as block, `+[]` coerces `[]` → 0.|

---

### **Q2 — String/Number Coercion**

```js
console.log('5' - 3);
console.log('5' + 3);
console.log('5' - '3');
```

| Expression  | Output | Your Explanation                                      |
| ----------- | ------ | ----------------------------------------------------- |
| `'5' - 3`   | `2`    | `-` operator coerces strings to numbers.              |
| `'5' + 3`   | `"53"` | `+` operator concatenates if any operand is a string. |
| `'5' - '3'` | `2`    | `-` operator coerces both strings to numbers.         |

---

## **Level 2: JS Weirdness**

### **Q6 — Empty array comparison**

```js
console.log([] == ![]);
```

| Output | Your Explanation                                                                                                                  |
| ------ | --------------------------------------------------------------------------------------------------------------------------------- |
| `true` | `[]` is truthy → `![]` → `false`. Compare `[] == false`: `[]` → `""` → Number(`""`) = 0, `Number(false)` = 0 → `0 == 0` → `true`. |

---

### **Q7 — Banana trick**

```js
console.log('b' + 'a' + + 'a' + 'a');
```

| Output     | Your Explanation                                                        |
| ---------- | ----------------------------------------------------------------------- |
| `"baNaNa"` | `'b' + 'a'` → `'ba'`; `+ 'a'` → `NaN`; `'ba' + NaN + 'a'` → `'baNaNa'`. |

---

### **Q8 — Assignment & Reference Trap**

```js
let a = { n: 1 };
let b = a;
a.x = a = { n: 2 };
console.log(a.x);
console.log(b.x);
```

| Output      | Your Explanation                                                                           |
| ----------- | ------------------------------------------------------------------------------------------ |
| `undefined` | `a.x` → `undefined` because `a` was reassigned before finishing property assignment.       |
| `{ n: 2 }`  | `b.x` → `{ n: 2 }` because `b` still points to old object; `a.x` was set on old reference. |

---

### **Q9 — Event Loop Timing**

```js
Promise.resolve().then(() => console.log('microtask'));
console.log('macrotask');
```

|Output|Your Explanation|
|---|---|
|`macrotask` → `microtask`|Synchronous code runs first (`macrotask`), then microtasks from promises.|

---

### **Q10 — React useState**

```jsx
function App() {
  const [count, setCount] = React.useState(0);
  setCount(count + 1);
  console.log(count);
  return null;
}
```

|Output|Your Explanation|
|---|---|
|`0`|State updates are asynchronous; console logs the value from the current render (closure).|

---

## **Level 3: Level Up — Senior JS + React**

### **Q1 — Coercion & Object.is**

```js
console.log(0 == '0');
console.log(0 === '0');
console.log(Object.is(0, -0));
console.log(Object.is(NaN, NaN));
```

|Expression|Output|Your Explanation|
|---|---|---|
|`0 == '0'`|`true`|`'0'` coerced to number 0 → 0 == 0|
|`0 === '0'`|`false`|Different types → strict equality fails|
|`Object.is(0, -0)`|`true`|Object.is considers +0 and -0 equal|
|`Object.is(NaN, NaN)`|`true`|Object.is considers NaN equal to itself|

---

### **Q2 — Arrays & Equality**

```js
console.log([1, 2, 3] + [4, 5, 6]);
console.log([] == []);
console.log([] == ![]);
```

|Output|Your Explanation|
|---|---|
|`"1,2,34,5,6"`|Arrays coerced to strings → concatenated|
|`false`|Different references|
|`true`|Coercion: `[] == ![]` → 0 == 0|

---

### **Q3 — Async/Await**

```js
console.log('start');
setTimeout(() => console.log('timeout'), 0);
Promise.resolve().then(() => console.log('promise'));
await Promise.resolve();
console.log('after await');
```

|Output|Your Explanation|
|---|---|
|`start` → `promise` → `after await` → `timeout`|Microtasks (promise/await) run before macro task (setTimeout)|

---

### **Q4 — React Closure + setTimeout**

```jsx
function App() {
  const [count, setCount] = React.useState(0);

  function logLater() {
    setTimeout(() => console.log('Count inside timeout:', count), 0);
  }

  React.useEffect(() => {
    setCount(1);
    logLater();
  }, []);

  console.log('Render:', count);
  return null;
}
```

|Output|Your Explanation|
|---|---|
|`Render: 0` → `Count inside timeout: 0` → `Render: 1`|`logLater` captures closure of initial render (`count = 0`); state updates schedule re-render.|

---

### **Q5 — Object Trickery**

```js
const obj = { a: 1, b: 2 };
console.log(Object.keys(obj) == Object.keys(obj));
console.log(Object.keys(obj) + []);
```

|Output|Your Explanation|
|---|---|
|`false`|Each `Object.keys()` returns a new array → different references|
|`"a,b"`|Array coerced to string when added to `[]`|

---

✅ **Cheat Sheet Summary**

- **Arrays + objects** → coerced to strings with `+`
    
- **Equality (`==`)** → triggers type coercion; `===` strict
    
- **Event loop** → microtasks (Promises) before macrotasks (setTimeout)
    
- **Closure traps** → old state captured in timeout/effect
    
- **React state** → `setState` asynchronous, logs current render value
    
- **Object keys** → reference equality matters
    

---
```mermaid
sequenceDiagram
    participant JS as 🧩 JavaScript Engine
    participant EQ as ⚖️ Equality & Coercion
    participant EL as 🔄 Event Loop
    participant CLS as 🧠 Closures
    participant REACT as ⚛️ React State
    %% --- Type Coercion ---
    JS->>EQ: empty array + empty array = empty string
    JS->>EQ: empty array + empty object = [object Object]
    JS->>EQ: empty object + empty array = 0
    Note right of EQ: Objects convert to strings. Curly braces at start = block.
    %% --- Equality ---
    EQ->>EQ: empty array == NOT empty array = true
    EQ->>EQ: 0 == string zero = true
    EQ->>EQ: 0 === string zero = false
    Note right of EQ: Double equals coerces types, triple equals checks type and value.
    
    %% --- Event Loop ---
    EQ->>EL: console.log start
    EL-->>EL: promise then await then timeout
    Note right of EL: Microtasks run before macrotasks.
    
    %% --- Closures ---
    EL->>CLS: var i with setTimeout logging i
    CLS-->>CLS: var gives 3 3 3 but let gives 0 1 2
    Note right of CLS: var has shared scope, let has block scope.
    
    %% --- React State ---
    CLS->>REACT: useEffect with setCount and setTimeout
    REACT-->>REACT: Render 0 then Timeout 0 then Render 1
    Note right of REACT: Effect runs after mount with stale closure.
```
    

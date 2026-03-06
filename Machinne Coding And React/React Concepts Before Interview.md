Calling `setState` creates an update and schedules work on the Fiber tree.  
React then creates a work-in-progress Fiber tree, reusing existing Fiber nodes where possible and creating new ones where needed.  
During reconciliation, React compares the work-in-progress fibers against the current fibers, determines identity using type and key, collects effect flags for insertions, updates, and deletions, and finally commits only the minimal required mutations to the real DOM.


| What you say          | What to say instead               |
| --------------------- | --------------------------------- |
| “send it to browser”  | “yield to the browser event loop” |
| “high priority queue” | “higher-priority lane”            |
| “React waits”         | “React defers work”               |
| “it cancels”          | “it aborts the in-flight request” |
| “stale data”          | “out-of-order response”           |



```
setState()
   ↓
Create Update (assign priority / lane)
   ↓
Schedule work on Fiber root
   ↓
──────────── Render Phase (Reconciliation) ────────────
   ↓
Pick highest-priority lane
   ↓
Process Fiber node (one unit of work)
   ↓
Diff old Fiber vs new element
   ↓
Create / reuse / mark Fiber
   ↓
Check shouldYield()
   ├── Yes → Pause & yield to browser
   └── No  → Continue
   ↓
Render phase completes (WIP Fiber tree ready)
──────────── End Render Phase ────────────
   ↓
──────────── Commit Phase ────────────
   ↓
Apply DOM mutations
   ↓
Run layout effects
   ↓
Run passive effects
──────────── End Commit Phase ────────────
   ↓
Browser paints


```

```
Low-priority render in progress
   ↓
High-priority update arrives
   ↓
Pause low-priority render
   ↓
Render high-priority update
   ↓
Commit high-priority DOM changes
   ↓
Resume / restart low-priority render
   ↓
Commit low-priority DOM changes

```

```
function createHooks() {
  let hooks = [];
  let index = 0;

  function reset() {
    index = 0;
  }

  function useMemo(factory, deps) {
    const hook = hooks[index];

    if (hook) {
      const [value, prevDeps] = hook;
      if (shallowEqualDeps(prevDeps, deps)) {
        index++;
        return value;
      }
    }

    const newValue = factory();
    hooks[index++] = [newValue, deps];
    return newValue;
  }

  function useCallback(cb, deps) {
    return useMemo(() => cb, deps);
  }

  return { useMemo, useCallback, reset };
}

```



```
(JSX / Source Code)
  ↓
Build step: JSX → AST → JavaScript
  ↓
Browser loads & executes JS
  ↓
Initial render creates Fiber tree
  ↓
----------------------------------
Runtime update cycle starts
----------------------------------
setState()
  ↓
Create update & enqueue it
  ↓
React schedules update (Fiber scheduler, priority-based)
  ↓
Render phase starts
  ↓
Component function re-runs
  ↓
New React element objects are created
  ↓
Work-in-progress Fiber tree is built
  ↓
Reconciliation (compare current vs work-in-progress Fibers)
  ↓
Mark minimal DOM mutations (effect flags)
  ↓
Commit phase
  ↓
Apply minimal changes to real DOM

```


```
┌──────────────┐
│ setState()   │
│ / update     │
└──────┬───────┘
       │
       ▼
┌──────────────────────┐
│ Assign Priority Lane │
│ (sync / transition)  │
└──────┬───────────────┘
       │
       ▼
┌─────────────────────────────┐
│ Begin Render Phase (Fiber)  │
│ - work unit by unit         │
│ - no DOM changes            │
└──────┬──────────────────────┘
       │
       ▼
┌─────────────────────────────┐
│ Time Slice Check            │
│ "Should I yield?"           │
└──────┬───────────┬─────────-┘
       │           │
     NO│           │YES
       │           │
       ▼           ▼
┌──────────────┐   ┌──────────────────────┐
│ Continue     │   │ Yield to Browser     │
│ Rendering    │   │ (pause React work)   │
└──────┬───────┘   └─────────┬────────────┘
       │                     │
       │                     ▼
       │         ┌──────────────────────────┐
       │         │ Browser handles:         │
       │         │ - input                  │
       │         │ - scroll                 │
       │         │ - paint                  │
       │         └─────────┬────────────────┘
       │                   │
       │                   ▼
       │      ┌─────────────────────────────┐
       │      │ Resume via Scheduler        │
       │      │ - requestIdleCallback       │
       │      │ - requestAnimationFrame     │
       │      └─────────┬───────────────────┘
       │                │
       └────────────────┘

```



```mermaid
flowchart TD
    A[setState] --> B[Create Update and assign priority]
    B --> C[Schedule work on Fiber root]

    C --> D[Render Phase Reconciliation]

    D --> E[Pick highest priority lane]
    E --> F[Process one Fiber node]
    F --> G[Diff old Fiber with new element]
    G --> H[Create reuse or mark Fiber]

    H --> I{Should yield}

    I -- Yes --> J[Pause render work]
    J --> K[Yield to browser scheduler]

    K --> L{Higher priority update arrives}

    L -- Yes --> M[Start render for high priority work]
    M --> N[Finish high priority render]
    N --> O[Commit high priority DOM changes]
    O --> P[Resume or restart paused render]
    P --> F

    L -- No --> Q[Resume paused render]
    Q --> F

    I -- No --> F

    F --> R[Render phase completes]

    R --> S[Commit Phase]
    S --> T[Apply DOM mutations]
    T --> U[Run layout effects]
    U --> V[Run passive effects]
    V --> W[Browser paints]


```
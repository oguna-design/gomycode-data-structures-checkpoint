# Data Structures: GoMyCode Checkpoint

Two problems, written as algorithms (pseudocode) with **arrays**, **nested loops**, a **procedure**, a **function**, and parameters passed **by value** and **by reference**. It was built for the GoMyCode Full-Stack Software Engineering program.

| File | What it solves |
|---|---|
| `problem-1-distinct-sum.algo` | Problem 1: the sum of the distinct elements of 2 sets |
| `problem-2a-dot-product-procedure.algo` | Problem 2, Q1 + Q2: the `dot_product` **procedure** + checking n pairs of vectors for orthogonality |
| `problem-2b-dot-product-function.algo` | Problem 2, Q3: the same algorithm with a `dot_product` **function** |

---

## Problem 1: Sum of Distinct Elements

**The task:** given 2 sets, add up the elements that appear in only **one** of them.

**Example:** Set 1 `[3, 1, 7, 9]`, Set 2 `[2, 4, 1, 9, 3]` → **13** (7 + 2 + 4)

**How it works** (following the brief's steps):
1. `sum := 0`
2. **Set 1 → set 2:** for each element of set 1, search all of set 2 (a nested loop). If it isn't there (`found = FALSE`), add it to `sum`.
3. **Set 2 → set 1:** do the same the other way round.

| Element | In the other set? | Added? |
|---|---|---|
| 3 | yes | no |
| 1 | yes | no |
| 7 | **no** | **+7** |
| 9 | yes | no |
| 2 | **no** | **+2** |
| 4 | **no** | **+4** |
| 1, 9, 3 | yes | no |

**Sum = 13** ✅

> **Note:** the brief says "the sum of all distinct elements", but its example (13) only counts the elements that are in **one** set. 1, 3 and 9 aren't counted even though they're distinct values. I followed the example and the brief's step-by-step method.

---

## Problem 2: Dot Product

The **dot product** of 2 vectors multiplies the matching positions, then adds the results:

```
v1 = [1, 2, 3]
v2 = [4, 5, 6]
ps = 1×4 + 2×5 + 3×6 = 32
```

2 vectors are **orthogonal** (at right angles) when their dot product is **0**. For example, `[1, 2] · [2, -1] = 2 - 2 = 0` ✅

### Q1: The procedure

```
PROCEDURE dot_product(v1, v2 : ARRAY_OF FLOAT[MAX]; size : INTEGER; VAR ps : FLOAT)
```

| Parameter | Passed | Why |
|---|---|---|
| `v1`, `v2` | **by value** | the procedure only reads them |
| `size` | **by value** | it only reads it |
| `VAR ps` | **by reference** | the procedure writes the answer into it, so the caller's `ps` changes |

### Q2: The algorithm for n pairs

- **Outer loop:** one turn per pair (`FOR pair FROM 1 TO n`)
- **Inner loops:** read the numbers of `v1`, then of `v2`
- Then it calls `dot_product(v1, v2, size, ps)`, and `ps` comes back filled in
- `IF (ps = 0)` → orthogonal, otherwise not orthogonal

### Q3: The function version

A function **returns** its answer, so `ps` is no longer a parameter:

```
FUNCTION dot_product(v1, v2 : ARRAY_OF FLOAT[MAX]; size : INTEGER) : FLOAT
```

| | Procedure (2a) | Function (2b) |
|---|---|---|
| How the answer comes back | through `VAR ps` (by reference) | `RETURN ps;` |
| The call | `dot_product(v1, v2, size, ps);` | `ps := dot_product(v1, v2, size);` |
| Parameters | 3 by value + 1 by reference | all by value |

Everything else in the algorithm stays the same.

---

## Requirements Checklist

| Requirement | Where |
|---|---|
| Problem 1 with arrays | `set1`, `set2 : ARRAY_OF INTEGER[MAX]` |
| Compare each element with the other set, then vice versa | the 2 nested loops in Problem 1 |
| Arrays for the vectors | `v1`, `v2 : ARRAY_OF FLOAT[MAX]` |
| Nested loops | Problem 1: set inside set. Problem 2: reading the vectors inside the pairs loop |
| Different ways of passing parameters | by value (`v1`, `v2`, `size`) + by reference (`VAR ps`) |
| A procedure, then a function | 2a and 2b |

---

## Test Cases

I checked all of these against a JavaScript version of the same logic:

**Problem 1**

| Set 1 | Set 2 | Sum |
|---|---|---|
| `[3, 1, 7, 9]` | `[2, 4, 1, 9, 3]` | 13 |
| `[1, 2, 3]` | `[1, 2, 3]` | 0 |
| `[5, 6]` | `[7]` | 18 |
| `[10, 20, 30]` | `[20, 40]` | 80 |

**Problem 2** (the procedure and the function give the same result)

| v1 | v2 | Dot product | Orthogonal? |
|---|---|---|---|
| `[1, 2]` | `[2, -1]` | 0 | ✅ yes |
| `[1, 2, 3]` | `[4, 5, 6]` | 32 | no |
| `[1, 0, 0]` | `[0, 1, 0]` | 0 | ✅ yes |
| `[1.5, -2]` | `[4, 3]` | 0 | ✅ yes |
| `[2, 3]` | `[1, 1]` | 5 | no |

---

## Notes

- **Arrays start at index 0.** That's why the loops run `FROM 0 TO size - 1`.
- **`MAX` (100)** is the biggest set or vector the arrays can hold. The real sizes (`n1`, `n2`, `size`) are read in at the start.
- Open the `.algo` files in VS Code with the **algo-gmc** extension to get syntax colours.

---

**Enoch Oguna** · GoMyCode Full-Stack Software Engineering · Nairobi, 2026

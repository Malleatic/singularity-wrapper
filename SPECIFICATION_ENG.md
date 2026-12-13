# Virtual Singularity Wrapper Based on Data Preservation

**Architecture for Reversible Computations Without Context Loss**

* **Author:** Omega_Void_heart / Malleatic
* **Date:** 13.12.2026

---

## Core Principle (System Philosophy)

In the real world, physical infinity does not exist—there are only concrete numbers and transcendent magnitudes that fall outside our current scale of measurement. In classical mathematics, zero acts either as a "shredder" (erasing data upon multiplication) or as a dead end (leading to non-existent infinity upon division).

In this system, zero is redefined as a **lossless archiver**: when a magnitude goes beyond the visible scale or cannot be distributed, it does not vanish or turn into abstract infinity, but collapses into a compact local data node (`0{ * a}` or `0{: a}`), preserving all information about its origin for reverse unfolding.

---

## Axioms of Arithmetic with Tags `0{ * a}` and `0{: a}`

> **Note:** First-level notation without an explicit depth exponent is equivalent to depth `1`: `x{ * a} = x{ * 1 a}` and `x{: a} = x{:1 a}`.

### 1. Axiom of Packing (Zero as an Archiver)
The interaction of any real number `a` (positive, negative, fractional, irrational, or zero) with zero does not destroy the number or trigger an error, but places it into a buffer tagged with the operation.

```text
a * 0 = 0{ * a}
a : 0 = 0{: a}
```

### 2. Axiom of Unpacking (Step-by-Step Key)
Since each operation with zero adds or removes exactly one level of depth, unpacking operates step by step. If the buffer depth is greater than one (`n > 1`), applying an operation with ordinary zero (opposite to the tag) reduces the depth by `1`. When the depth reaches one (`n = 1`), the buffer finally unfolds into an ordinary number. Empty buffers `0{ * 1 0}` and `0{:1 0}` are not equal to ordinary zero and unpack into `0`.

```text
0{ * n a} : 0 = 0{ * (n - 1) a}  (for n > 1)
0{:n a} * 0 = 0{:(n - 1) a}    (for n > 1)
0{ * 1 a} : 0 = a              (including 0{ * 1 0} : 0 = 0)
0{:1 a} * 0 = a                (including 0{:1 0} * 0 = 0)
```

### 3. Axiom of Carrier and Multiplier
In expressions of the form `x{ * a}` or `x{: a}`, the digit `0` before the braces denotes a neutral carrier (empty stream). Any non-zero number `x` (where `x != 0`) acts as an external multiplier that is multiplied by the contents of the braces upon unpacking.

```text
x{ * a} : 0 = x * a    (for x != 0)
x{: a} * 0 = x * a     (for x != 0)
x{ * 1 a} : 0 = x * a
```

### 4. Axiom of Mutual Neutralization (Collision of Opposite Tags)
When multiplying two buffers with opposite tags (`*` and `:`), their archival wrappers cancel each other out, while the inner numbers are multiplied normally, accounting for external multipliers `x` and `y` if present.

```text
0{ * a} * 0{: b} = a * b
x{ * a} * y{: b} = (x * a) * (y * b)

0{ * n a} * 0{:n b} = a * b
x{ * n a} * y{:n b} = (x * a) * (y * b)

for n > m:
0{ * n a} * 0{:m b} = 0{ * (n - m) (a * b)}
x{ * n a} * y{:m b} = (x * y){ * (n - m) (a * b)}

for m > n:
0{ * n a} * 0{:m b} = 0{:(m - n) (a * b)}
x{ * n a} * y{:m b} = (x * y){:(m - n) (a * b)}
```

### 5. Axiom of Buffer Division (Subtraction and Accumulation of Depths)
When dividing two buffers with identical tags, their depths are subtracted: if the depths are equal (`n = m`), the wrappers cancel out completely; if the dividend has greater depth (`n > m`), its tag remains with depth difference (`n - m`); if the divisor has greater depth (`m > n`), the tag inverts to the opposite one with difference (`m - n`). When dividing buffers with different tags, the dividend's tag is preserved and the depths are added (`n + m`).

```text
0{ * n a} : 0{ * n b} = a : b
0{:n a} : 0{:n b} = a : b
x{ * n a} : y{ * n b} = (x * a) : (y * b)
x{:n a} : y{:n b} = (x * a) : (y * b)

for n > m:
0{ * n a} : 0{ * m b} = 0{ * (n - m) (a : b)}
0{:n a} : 0{:m b} = 0{:(n - m) (a : b)}
x{ * n a} : y{ * m b} = (x : y){ * (n - m) (a : b)}
x{:n a} : y{:m b} = (x : y){:(n - m) (a : b)}

for m > n:
0{ * n a} : 0{ * m b} = 0{:(m - n) (a : b)}
0{:n a} : 0{:m b} = 0{ * (m - n) (a : b)}
x{ * n a} : y{ * m b} = (x : y){:(m - n) (a : b)}
x{:n a} : y{:m b} = (x : y){ * (m - n) (a : b)}

for different tags:
0{ * n a} : 0{:m b} = 0{ * (n + m) (a : b)}
0{:n a} : 0{ * m b} = 0{:(n + m) (a : b)}
x{ * n a} : y{:m b} = (x : y){ * (n + m) (a : b)}
x{:n a} : y{ * m b} = (x : y){:(n + m) (a : b)}
```

### 6. Axiom of Archiving Depth (Buffer Degree)
The system uses a single container equipped with a numerical depth counter (degree `n >= 1`) following the operation tag (`0{ * n a}` or `0{:n a}`). Repeatedly applying the same operation with zero or multiplying buffers with identical tags does not create nested braces, but increments the degree within a single node:

```text
a * 0 = 0{ * 1 a}
a : 0 = 0{:1 a}
0{ * n a} * 0 = 0{ * (n + 1) a}
0{:n a} : 0 = 0{:(n + 1) a}
0{ * n a} * 0{ * m b} = 0{ * (n + m) (a * b)}
0{:n a} * 0{:m b} = 0{:(n + m) (a * b)}
x{ * n a} * y{ * m b} = (x * y){ * (n + m) (a * b)}
x{:n a} * y{:m b} = (x * y){:(n + m) (a * b)}
```

### 7. Axiom of General Operations
Any ordinary non-zero number `k` or another buffer interacting with a node is integrated according to four strict rules accounting for depth:

**First Rule: Addition and Subtraction (Scale Hierarchy).**  
An ordinary number `k` is added or subtracted directly inside the buffer braces at any depth `n` while preserving the tag (if an external multiplier `x` is present before the braces, it is first multiplied into the contents). Two buffers can only be added or subtracted at the same depth (`n = m`). If the depths differ, the larger scale dominates: for the `*` tag, the smaller depth wins (`n < m`), whereas for the `:` tag, the greater depth wins (`n > m`). When different tags (`*` and `:`) meet, the division node `:` always absorbs the multiplication node `*` at any depth.

```text
0{ * n a} + k = 0{ * n (a + k)}
0{ * n a} - k = 0{ * n (a - k)}
k - 0{ * n a} = 0{ * n (k - a)}
0{:n a} + k = 0{:n (a + k)}
0{:n a} - k = 0{:n (a - k)}
k - 0{:n a} = 0{:n (k - a)}

for equal depth (n = m):
x{ * n a} + y{ * n b} = 0{ * n (x * a + y * b)}
x{ * n a} - y{ * n b} = 0{ * n (x * a - y * b)}
x{:n a} + y{:n b} = 0{:n (x * a + y * b)}
x{:n a} - y{:n b} = 0{:n (x * a - y * b)}

for different depths with identical tags:
x{ * n a} + y{ * m b} = x{ * n a}       (for n < m)
x{ * n a} - y{ * m b} = x{ * n a}       (for n < m)
x{ * n a} - y{ * m b} = (-y){ * m b}    (for n > m)
x{:n a} + y{:m b} = x{:n a}             (for n > m)
x{:n a} - y{:m b} = x{:n a}             (for n > m)
x{:n a} - y{:m b} = (-y){:m b}          (for n < m)

for different tags (any n and m):
x{ * n a} + y{:m b} = y{:m b}
y{:m b} + x{ * n a} = y{:m b}
y{:m b} - x{ * n a} = y{:m b}
x{ * n a} - y{:m b} = (-y){:m b}
```

**Second Rule: Multiplication (External Scaling).**  
An ordinary number `k` becomes an external multiplier before the braces without changing the depth `n`. If a non-zero multiplier `x` is already present before the braces, they are multiplied together.

```text
0{ * n a} * k = k{ * n a}
0{:n a} * k = k{:n a}
x{ * n a} * k = (x * k){ * n a}
x{:n a} * k = (x * k){:n a}
```

**Third Rule: Division of a Buffer by an Ordinary Number.**  
An ordinary number `k` divides the inner contents of the buffer (if `0` precedes the braces) or divides the external multiplier `x`. The depth `n` remains unchanged.

```text
0{ * n a} : k = 0{ * n (a : k)}
0{:n a} : k = 0{:n (a : k)}
x{ * n a} : k = (x : k){ * n a}
x{:n a} : k = (x : k){:n a}
```

**Fourth Rule: Division of an Ordinary Number by a Buffer (Tag Inversion).**  
When dividing an ordinary number `k` by an archival node, the tag inside the buffer inverts to the opposite one while keeping depth `n`, and `k` is divided by the node's contents (accounting for the multiplier `x` if present). If the buffer contains `0`, it collapses into a single layer without nesting.

```text
For a != 0:
k : 0{ * n a} = 0{:n (k : a)}
k : 0{:n a} = 0{ * n (k : a)}
k : x{ * n a} = 0{:n (k : (x * a))}
k : x{:n a} = 0{ * n (k : (x * a))}

For a = 0:
k : 0{ * n 0} = 0{:n k}
k : 0{:n 0} = 0{ * n k}
```

### 8. Axiom of Priority and Powers of Zero
Operations involving buffers with zero or with each other take highest precedence over ordinary multiplication and division. Free commutation of multipliers around zero is prohibited, as zero acts as an archiving/unpacking operator.

```text
a : (0 * 0{:n b}) != (a : 0) * 0{:n b}
```

**Power of Zero Rule:**  
Multiplying or dividing by `0^n` for any natural number `n >= 1` is equivalent to applying the operation with zero `n` times sequentially, which according to Axiom 6 immediately forms a stable buffer of depth `n`.

```text
a * 0^n = 0{ * n a}
a : 0^n = 0{:n a}
0{ * m a} * 0^n = 0{ * (m + n) a}
0{:m a} : 0^n = 0{:(m + n) a}
```

# Lossless Data-Preserving Singularity Wrapper (Division by 0)

**An Architecture for Reversible Computations Without Context Loss**

* **Author:** Omega_Void_heart / Malleatic
* **Date:** 12.12.2026

---

## Core Principle (System Philosophy)

In the real world, physical infinity does not exist — there are only specific numbers and extreme magnitudes that go beyond our current scale of measurement. In classical mathematics, zero acts either as a shredder (erasing data upon multiplication) or as a dead end (leading to non-existent infinity upon division).

In this system, zero is redefined as a **lossless archiver**: when a quantity goes beyond the visible scale or cannot be distributed, it does not vanish or turn into an abstract infinity, but collapses into a compact local data node (`0{* a}` or `0{: a}`), preserving all information about its origin for reverse unpacking.

---

## Axioms of Arithmetic with Tags `0{* a}` and `0{: a}`

### 1. Axiom of Packing (Zero as an Archiver)
The interaction of any real number `a` (positive, negative, fractional, irrational, or zero) with zero does not destroy this number or cause an error, but places it into a buffer with an operation tag.

```text
a * 0 = 0{* a}
a : 0 = 0{: a}
```

### 2. Axiom of Unpacking (The Opposite Key)
To extract a number from the buffer back into ordinary arithmetic, one must apply the operation opposite to the one indicated on the tag inside the brackets..

```text
0{* a} : 0 = a (включая 0{* 0} : 0 = 0)
0{: a} * 0 = a (включая 0{: 0} * 0 = 0)
```

### 3. Axiom of Carrier and Multiplier
In expressions of the form `x{* a}` or `x{: a}`, the digit `0` before the brackets denotes a neutral carrier (empty stream). Any non-zero number `x` (where `x != 0`) acts as an external multiplier that is multiplied by the contents of the brackets upon unpacking.

```text
x{* a} : 0 = x * a  (for x != 0)
x{: a} * 0 = x * a  (for x != 0)
```

### 4. Axiom of Mutual Neutralization (Encounter of Opposite Tags)
When multiplying two buffers with opposite tags (`*` and `:`), their archival shells cancel each other out, and the numbers inside are multiplied as ordinary numbers, taking into account external multipliers `x` and `y`, if present.

```text
0{* a} * 0{: b} = a * b
x{* a} * y{: b} = (x * a) * (y * b)
```

### 5. Axiom of Buffer Division (Cancellation and Preservation of Tags)
When dividing two buffers with identical tags, their zero shells cancel out, whereas when dividing buffers with different tags, the tag of the dividend is preserved.

```text
0{* a} : 0{* b} = a : b
0{: a} : 0{: b} = a : b
0{* a} : 0{: b} = 0{* (a : b)}
0{: a} : 0{: b} = 0{: (a : b)}
x{* a} : y{* b} = (x * a) : (y * b)
```

### 6. Axiom of Archiving Depth (Buffer Degree)
The system uses a single container with a numerical depth counter (degree n ≥ 1) placed after the operation tag (0{*n a} or 0{:n a}). Repeatedly applying the same zero operation or multiplying buffers with identical tags does not create nested brackets, but instead increments the degree within a single node:

```text
a * 0 = 0{*1 a}
a : 0 = 0{:1 a}
0{n a} * 0 = 0{(n + 1) a}
0{:n a} : 0 = 0{:(n + 1) a}
0{*n a} * 0{m b} = 0{(n + m) (a * b)}
0{:n a} * 0{:m b} = 0{:(n + m) (a * b)}
x{*n a} * y{m b} = (x * y){(n + m) (a * b)}
x{:n a} * y{:m b} = (x * y){:(n + m) (a * b)}
```

### 7. Axiom of General actions
Any ordinary non-zero number `k`, when interacting with a buffer, does not remain a separate term or factor, but is integrated into the node according to four strict rules:

**First rule: addition and subtraction (content shift).**  
An ordinary number `k` is added or subtracted directly inside the buffer brackets while preserving the tag. If an external non-zero multiplier `x != 0` is already present before the brackets, it is first multiplied with the contents inside the brackets (`x{* a}` -> `0{* (x * a)}`), and only then is `k` added or subtracted.

```text
0{* a} + k = 0{* (a + k)}
k + 0{* a} = 0{* (k + a)}
0{* a} - k = 0{* (a - k)}  
0{: a} + k = 0{: (a + k)}  
0{: a} - k = 0{: (a - k)}

k - 0{* a} = 0{* (k - a)}
k - 0{: a} = 0{: (k - a)}

0{* a} + 0{* b} = 0{* (a + b)}
0{* a} - 0{* b} = 0{* (a - b)}
0{: a} + 0{: b} = 0{: (a + b)}
0{: a} - 0{: b} = 0{: (a - b)}
x{* a} + y{* b} = 0{* (x * a + y * b)}
x{* a} - y{* b} = 0{* (x * a - y * b)}
x{: a} + y{: b} = 0{: (x * a + y * b)}
x{: a} - y{: b} = 0{: (x * a - y * b)}

0{* a} + 0{: b} = 0{: b}
0{: b} + 0{* a} = 0{: b}
0{: b} - 0{* a} = 0{: b}
0{* a} - 0{: b} = 0{: (-b)}
x{* a} + y{: b} = y{: b}
y{: b} + x{* a} = y{: b}
y{: b} - x{* a} = y{: b}
x{* a} - y{: b} = (-y){: b}
```

**Second rule: multiplication (external scaling).**  
An ordinary number `k` becomes an external multiplier before the brackets. If a non-zero multiplier `x` was already present before the brackets, they are multiplied together.

```text
0{* a} * k = k{* a}
0{: a} * k = k{: a}
x{* a} * k = (x * k){* a}
x{: a} * k = (x * k){: a}
```

**Third rule: division of a buffer by an ordinary number.**  
An ordinary number `k` divides the inner contents of the buffer if there is a zero before the brackets, or divides the external multiplier `x` if one is present.

```text
0{* a} : k = 0{* (a : k)}
0{: a} : k = 0{: (a : k)}
x{* a} : k = (x : k){* a}
x{: a} : k = (x : k){: a}
```

**Fourth rule: division of an ordinary number by a buffer (tag inversion).**  
When dividing an ordinary number `k` by an archival node, the tag inside the buffer changes to the opposite one, and the number `k` itself is divided by the contents of the node (taking into account the external multiplier `x`, if present).

```text
При a != 0:
k : 0{* a} = 0{: (k : a)}
k : 0{: a} = 0{* (k : a)}
При a = 0 (схлопывание в один слой без вложенности):
k : 0{* 0} = 0{: k}
k : 0{: 0} = 0{* k}

k : x{* a} = 0{: (k : (x * a))}
k : x{: a} = 0{* (k : (x * a))}
```

### 8. Axiom of Priority and Prohibition of Free Permutation
Operations involving the interaction of buffers with zero or with each other have the highest priority over ordinary multiplication and division. Free permutation of factors around zero is prohibited, as zero acts as an archiving/unpacking operator.

```text
a : (0 * 0{: b}) != (a : 0) * 0{: b}
```

**Rule of Zero Power:** Division by `0^n` for any natural number `n >= 1` is equivalent to `n`-fold sequential division by `0` (which, by Axiom 6, immediately collapses into the stable buffer `0{: a}`).


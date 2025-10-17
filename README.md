# 8-Bit Ripple Carry Adder

## Overview
This project is an **8-bit ripple carry adder** constructed entirely from basic logic gates using **half adders chained together**.  
It performs binary addition on two 8-bit inputs (`A[7:0]` and `B[7:0]`) and outputs an 8-bit sum along with a single **overflow indicator LED**.  

- **Inputs:** `A[7:0]`, `B[7:0]`
- **Outputs:** `S[7:0]`, `OVF`
- **Logic Components:** XOR, AND, OR gates
- **Display:** 9 LEDs (8 for the sum bits, 1 for the overflow flag)
- **Carry Propagation:** Ripple carry (chained half adders)

This adder works for both **unsigned** and **two’s complement signed** addition.  
When used with signed numbers, the **overflow LED** indicates a two’s complement overflow.

---

## Design Overview

### Basic Building Block: Half Adder
The half adder is the core logic element. It takes two single-bit inputs and produces a one-bit **sum** and a one-bit **carry** output.

**Logic Diagram:**


**Full Adder Truth Table**

| A | B | Cin | SUM | Cout |
|:-:|:-:|:---:|:---:|:----:|
| 0 | 0 |  0  |  0  |  0   |
| 0 | 0 |  1  |  1  |  0   |
| 0 | 1 |  0  |  1  |  0   |
| 0 | 1 |  1  |  0  |  1   |
| 1 | 0 |  0  |  1  |  0   |
| 1 | 0 |  1  |  0  |  1   |
| 1 | 1 |  0  |  0  |  1   |
| 1 | 1 |  1  |  1  |  1   |

**Minimal Boolean Expressions:**
SUM = A ⊕ B ⊕ Cin
Cout = (A · B) + (Cin · (A ⊕ B))


The adder chains eight of these full adders together.  
Each stage’s carry-out feeds the next stage’s carry-in, forming a ripple structure.



The **carry ripples** from the least significant bit (LSB) to the most significant bit (MSB).  
The final carry-out (`C8`) is used to determine overflow.

---

### Overflow Detection

For **two’s complement** addition, overflow occurs when the carry into the MSB and the carry out of the MSB differ.




- `OVF = 1` → Overflow occurred  
- `OVF = 0` → No overflow

If you’re only doing **unsigned addition**, overflow can simply be taken as `C8`.

---

## LED Output Mapping

| LED | Signal | Description |
|:---:|:-------|:-------------|
| 0–7 | S[0–7] | Sum bits (LSB to MSB) |
| 8   | OVF    | Overflow flag |

---

## Design Reasoning

- **Simplicity:** Using chained half adders keeps the design easy to visualize and build with discrete gates or basic ICs.
- **Scalability:** The ripple carry structure can easily be extended to larger bit-widths.
- **Educational clarity:** Each stage’s function (sum and carry propagation) is easy to trace and debug with LEDs.
- **Two’s complement support:** By using XOR-based sum logic and standard carry chaining, the circuit naturally supports signed arithmetic without modification.

The tradeoff is **speed** — ripple carry adders are slower than more advanced designs (like carry look-ahead adders), since each carry must propagate through all stages. However, for an 8-bit logic-gate-level build, the simplicity outweighs the delay.

---

## Summary

| Feature | Description |
|:--------|:-------------|
| **Type** | 8-bit ripple carry adder |
| **Logic Used** | XOR, AND, OR |
| **Inputs** | 8-bit A, 8-bit B |
| **Outputs** | 8-bit Sum, 1-bit Overflow |
| **Number of Adders** | 8 full adders (built from chained half adders) |
| **Overflow Detection** | OVF = C7 ⊕ C8 |
| **Applications** | Basic ALU design, binary arithmetic circuits, two’s complement addition |

---


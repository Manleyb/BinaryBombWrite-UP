# x86-64 Binary Bomb Defusal

A comprehensive reverse engineering analysis of a multi-phase "binary bomb" challenge. Each phase requires discovering a specific input string through assembly analysis using GDB and static analysis techniques.

## Overview

The binary bomb consists of 6 phases, each expecting a specific input. Incorrect inputs trigger an "explosion" (program termination). This project documents the reverse engineering methodology used to defuse each phase.

## Tools Used

- **GDB** (GNU Debugger 12.1)
- **objdump** - Disassembly
- **strings** - Static string extraction
- **Ghidra** - Decompilation (supplementary)

## Phase Solutions

### Phase 1: String Comparison

**Solution:** `Border relations with Canada have never been better.`

**Analysis:**
```asm
0x400ee4 <+4>:  mov    $0x402400,%esi
0x400ee9 <+9>:  call   0x401338 <strings_not_equal>
```

Simple string comparison - extract the target string from the address:
```bash
(gdb) x/s 0x402400
0x402400: "Border relations with Canada have never been better."
```

---

### Phase 2: Arithmetic Sequence

**Solution:** `1 2 4 8 16 32`

**Analysis:**
```asm
0x400f0a <+14>: cmpl   $0x1,(%rsp)       # First number must be 1
0x400f17 <+27>: mov    -0x4(%rbx),%eax   # Load previous number
0x400f1a <+30>: add    %eax,%eax         # Double it
0x400f1c <+32>: cmp    %eax,(%rbx)       # Compare with current
```

The phase reads 6 numbers, validates the first is 1, then checks each subsequent number is double the previous (geometric sequence with ratio 2).

---

### Phase 3: Switch Statement

**Solution:** `4 389` (one of multiple valid solutions)

**Analysis:**
```asm
0x400f6a <+39>: cmpl   $0x7,0x8(%rsp)    # First number must be 0-7
0x400f75 <+50>: jmp    *0x402470(,%rax,8) # Jump table
```

Implements a switch statement with cases 0-7. Each case loads a different value into `%eax` that must match the second input:

| Case | Value (hex) | Value (decimal) |
|------|-------------|-----------------|
| 0 | 0xcf | 207 |
| 1 | 0x2c3 | 707 |
| 2 | 0x100 | 256 |
| 3 | 0x185 | 389 |
| 4 | 0x185 | 389 |
| 5 | 0x185 | 389 |
| 6 | 0x185 | 389 |
| 7 | 0x0 | 0 |

---

### Phase 4: Recursive Function

**Solution:** `7 0`

**Analysis:**
```asm
# func4 implements binary search
0x400fd4 <+6>:  sub    %esi,%eax         # high - low
0x400fd8 <+10>: shr    $0x1f,%ecx        # Sign bit
0x400fdb <+13>: add    %ecx,%eax         # Adjustment
0x400fdd <+15>: sar    %eax              # Divide by 2
0x400fdf <+17>: lea    (%rax,%rsi,1),%ecx # mid = (high-low)/2 + low
```

The function performs a binary search-like recursion. With bounds [0, 14], the midpoint is 7. The function returns 0 only when input equals midpoint on first iteration.

Second number must be 0:
```asm
0x401051 <+69>: cmpl   $0x0,0xc(%rsp)    # Second input must be 0
```

---

### Phase 5: String Cipher

**Solution:** `ionefg`

**Analysis:**
```asm
0x401096 <+52>: and    $0xf,%edx         # Mask lower 4 bits
0x401099 <+55>: movzbl 0x4024b0(%rdx),%edx # Index into lookup table
```

Input must be 6 characters. Each character's lower 4 bits index into a lookup table to produce a new character. The result must equal "flyers".

**Lookup table at 0x4024b0:** `maduiersnfotvbyl`

**Reverse mapping:**
| Target | Index | ASCII (lower 4 bits) | Example char |
|--------|-------|---------------------|--------------|
| f | 9 | 0x9 | i (0x69) |
| l | 15 | 0xf | o (0x6f) |
| y | 14 | 0xe | n (0x6e) |
| e | 5 | 0x5 | e (0x65) |
| r | 6 | 0x6 | f (0x66) |
| s | 7 | 0x7 | g (0x67) |

---

### Phase 6: Linked List Reordering

**Solution:** `4 3 2 1 6 5`

**Analysis:**
```asm
0x401138 <+68>: mov    (%rsp,%rax,4),%eax
0x40113b <+71>: cmp    %eax,0x0(%rbp)
0x40113e <+74>: jne    0x401145          # All numbers must be unique
```

The phase requires:
1. Six unique numbers (1-6)
2. Numbers are transformed: `value = 7 - input`
3. Transformed values index into a linked list
4. Linked list nodes must be in descending order by value

**Node values:**
```bash
(gdb) x/d &node1  # 332
(gdb) x/d &node2  # 168
(gdb) x/d &node3  # 924
(gdb) x/d &node4  # 691
(gdb) x/d &node5  # 477
(gdb) x/d &node6  # 443
```

**Descending order:** node3 (924) > node4 (691) > node5 (477) > node6 (443) > node1 (332) > node2 (168)

**Required positions:** 3, 4, 5, 6, 1, 2

**Apply transformation (7 - position):** 4, 3, 2, 1, 6, 5

---

## Key Techniques

### Setting Up GDB

```bash
gdb ./bomb
(gdb) break explode_bomb    # Safety breakpoint
(gdb) break phase_1         # Phase-specific breakpoint
(gdb) run solutions.txt     # Run with partial solutions
```

### Useful GDB Commands

```bash
disassemble phase_N         # View phase disassembly
x/s 0x402400               # Examine string
x/6d $rsp                  # View 6 integers on stack
x/d &nodeN                 # View linked list node value
info registers             # Current register state
```

### Pattern Recognition

| Pattern | Likely Logic |
|---------|--------------|
| `call <read_six_numbers>` | Input is 6 integers |
| `call <strings_not_equal>` | String comparison |
| `jmp *table(,%rax,8)` | Switch statement |
| Recursive `call` to same function | Binary search or tree |
| Loop with pointer arithmetic | Linked list traversal |

## Complete Solution File

```
Border relations with Canada have never been better.
1 2 4 8 16 32
4 389
7 0
ionefg
4 3 2 1 6 5
```

## References

- [CMU Binary Bomb Lab](http://csapp.cs.cmu.edu/3e/bomblab.pdf)
- [x86-64 GDB Quick Reference](http://csapp.cs.cmu.edu/2e/docs/gdbnotes-x86-64.txt)
- Computer Systems: A Programmer's Perspective (CS:APP)

## License

MIT License

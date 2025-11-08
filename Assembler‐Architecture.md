# 🧩 Assembler Architecture

The assembler consists of multiple components working together to convert RISC-V assembly instructions into machine code.

---

## 🔸 Core Components
1. **Assembler.cpp**
   - Handles instruction parsing
   - Converts mnemonics to binary
2. **main.cpp**
   - Wrapper for input/output operations
   - Interfaces with Node.js in the web version
3. **assembler_runtime**
   - Compiled binary executed by `server.js`

---

## 🧱 Data Flow
```
Assembly File (.asm)
     ↓
Assembler (C++)
     ↓
Machine Code Output (.mc)
```

---

## 🧩 Function Categories
| Function Type | Description |
|----------------|-------------|
| Arithmetic | add, sub, mul, div |
| Logical | and, or, xor |
| Branch | beq, bne |
| Load/Store | lw, sw |
| Jump | jal, jalr |

---

## ⚙️ Improvements Planned
- Support for more instruction formats (R-type, I-type, S-type)
- Improved error handling
- Optimized register mapping

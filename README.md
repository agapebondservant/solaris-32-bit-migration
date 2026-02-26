# Migration Guide: 32-bit Solaris to 64-bit

# QUICK VERSION:

## Step 1: Understand the Data Model Change
- The key difference is the **LP64 model** (Long and Pointer are 64-bit)
- In 32-bit: `int` = 32-bit, `long` = 32-bit, pointer = 32-bit
- In 64-bit: `int` = 32-bit, `long` = 64-bit, pointer = 64-bit

## Step 2: Include Required Headers
```c
#include <sys/types.h>    // Pulls in _ILP32 or _LP64 definitions
#include <inttypes.h>     // Fixed-width integer types and format macros
```

## Step 3: Fix Data Type Assumptions
- **Don't assume `int` and pointer are the same size** - Use `intptr_t` or `uintptr_t` for pointer-sized integers
- **Don't assume `int` and `long` are the same size** - Use fixed-width types like `int32_t`, `int64_t` where size matters
- **Check unions** - Ensure union members don't assume specific sizes
- **Check structure padding** - Structures may change alignment/offset

## Step 4: Fix Format Strings
```c
// Instead of %ld or %lx for pointers, use:
printf("%p", (void*)ptr);  // Recommended

// For explicit size:
printf("%" PRIxPTR, (uintptr_t)ptr);
```

## Step 5: Specify Constant Types
```c
// Use appropriate suffixes:
int64_t val = 0x123456789LL;   // Use LL for 64-bit constants
uintptr_t addr = 0xFFFFFFFFUL; // Use UL for pointer-sized constants
```

## Step 6: Run lint for 64-bit Checks
```bash
lint -errchk=longptr64 source.c
```

## Step 7: Compile as Both 32-bit and 64-bit
```bash
# 32-bit compilation
cc -m32 -o app32 source.c

# 64-bit compilation
cc -m64 -o app64 source.c
```

## Step 8: Test Both Versions
- Run both 32-bit and 64-bit binaries on a 64-bit OS
- Verify output is identical

## Key Issues to Watch For
1. **Sign extension** - Casting signed to unsigned
2. **Pointer arithmetic** - Use pointer types, not integers
3. **Derived types** - Types like `size_t`, `ptrdiff_t` change size
4. **Array indexing** - Don't assume `long` can hold array indices for large arrays

## Checklist Summary
- [ ] Read the LP64 conversion guidelines
- [ ] Review all data structures and interfaces
- [ ] Include `sys/types.h`
- [ ] Move prototypes to headers
- [ ] Run lint with `-errchk=longptr64`
- [ ] Compile both 32-bit and 64-bit versions
- [ ] Test output consistency between versions

# DETAILED VERSION:
# Migration Guide: 32-bit Solaris to 64-bit
## For Beginners - Detailed Explanation

---

## Step 1: Understand the Data Model Change

### What is LP64?
In 32-bit systems, memory addresses use 32 bits, meaning they can address up to 4GB of memory. In 64-bit systems, addresses use 64 bits, allowing for vastly more memory.

### Why does this matter for code?
When you write code, different data types have different sizes:

| Type    | 32-bit (ILP32) | 64-bit (LP64) |
|---------|----------------|---------------|
| int     | 4 bytes        | 4 bytes       |
| long    | 4 bytes        | 8 bytes       |
| pointer | 4 bytes        | 8 bytes       |

**Key insight:** In 32-bit code, you could use `int` to hold a pointer value. In 64-bit, this will break because an `int` is still 4 bytes but pointers are now 8 bytes.

---

## Step 2: Include Required Headers

### sys/types.h
This header defines important types that change size between 32-bit and 64-bit:
- `size_t` - used for sizes (4 bytes in 32-bit, 8 bytes in 64-bit)
- `ssize_t` - signed version of size_t
- `off_t` - file offsets
- It also defines `_ILP32` (for 32-bit) or `_LP64` (for 64-bit) automatically

### inttypes.h
This provides fixed-width types that are the same size regardless of platform:
- `int32_t` - always 32-bit signed
- `int64_t` - always 64-bit signed
- `uintptr_t` - unsigned integer big enough to hold a pointer
- Format specifier macros like `PRId64`, `PRIxPTR`

---

## Step 3: Fix Data Type Assumptions

### Don't assume int and pointer are the same size
```c
// BAD - assumes pointer fits in int
int *ptr = malloc(100);
int addr = (int)ptr;  // TRUNCATES pointer on 64-bit!

// GOOD - use proper types
int *ptr = malloc(100);
uintptr_t addr = (uintptr_t)ptr;  // Works on both 32 and 64-bit
```

### Don't assume int and long are the same size
```c
// BAD - assumes long is 32-bit
long value = 0x12345678;

// GOOD - explicitly specify
long value = 0x12345678LL;  // LL suffix ensures 64-bit literal
```

### Check unions
Unions share memory, so the largest member determines union size:
```c
// POTENTIALLY PROBLEMATIC
union {
    int i;
    void *ptr;  // In 64-bit, this union is 8 bytes, not 4
} u;
```

### Check structure padding
Structures may change size and alignment:
```c
struct example {
    char c;    // 1 byte
    void *p;   // 8 bytes on 64-bit (may add 7 bytes padding after c)
    long l;    // 8 bytes on 64-bit
};
// Structure size: 24 bytes on 64-bit vs 12 on 32-bit
```

---

## Step 4: Fix Format Strings

### The problem with printf
printf doesn't know types at runtime - it relies on format strings. Using the wrong specifier causes crashes or garbage output.

```c
void *ptr = malloc(100);

// BAD - %ld expects 32-bit long, but ptr is 64-bit
printf("Pointer is at %ld\n", (long)ptr);  // WRONG!

// GOOD - use %p for pointers
printf("Pointer is at %p\n", ptr);  // Works correctly

// Also good - use inttypes.h macros
printf("Pointer is at %" PRIxPTR "\n", (uintptr_t)ptr);
```

### Common format specifiers for 64-bit
| Type | Format | Notes |
|------|--------|-------|
| int64_t | %PRId64 or %lld | Use PRId64 for portability |
| uint64_t | %PRIu64 or %llu | |
| uintptr_t | %PRIxPTR | Hex pointer |
| size_t | %zu | z modifier for size_t |
| ssize_t | %zd | |

---

## Step 5: Specify Constant Types

### Why suffixes matter
In C, integer constants don't have a type until assigned. The compiler picks a type, and it might pick wrong.

```c
// PROBLEM
unsigned long addr = 0xFFFFFFFF;  // In 32-bit: works. In 64-bit: might be sign-extended!

// SOLUTION - use suffixes
unsigned long addr = 0xFFFFFFFFUL;     // UL = unsigned long
unsigned long long addr = 0xFFFFFFFFULL;  // ULL = unsigned long long
int64_t value = 0x123456789LL;        // LL = long long
```

### Common suffixes
- `L` - long (32-bit in ILP32, 64-bit in LP64)
- `LL` - long long (64-bit on both)
- `UL` - unsigned long
- `ULL` - unsigned long long

---

## Step 6: Run lint for 64-bit Checks

### What is lint?
lint is a static analysis tool that catches potential errors before runtime. The Solaris lint tool has specific checks for 64-bit issues.

### How to use it
```bash
# Run lint with 64-bit pointer and long checking
lint -errchk=longptr64 source.c

# Also run in 32-bit mode to compare
lint -errchk=longptr32 source.c
```

### What it catches
- Pointer to integer conversions that might truncate
- Assignments that might lose data
- Format string mismatches

---

## Step 7: Compile as Both 32-bit and 64-bit

### Why both?
- Ensures your code works in both environments
- Catches issues early
- Some code genuinely only needs 32-bit, but single-source is preferred

### Compiler flags
```bash
# 32-bit compilation
cc -m32 -o app32 source.c

# 64-bit compilation  
cc -m64 -o app64 source.c
```

### Common makefile setup
```makefile
CC = cc
CFLAGS = -O -g

# Build both
all: app32 app64

app32: source.c
	$(CC) $(CFLAGS) -m32 -o $@ $<

app64: source.c
	$(CC) $(CFLAGS) -m64 -o $@ $<
```

---

## Step 8: Test Both Versions

### Why test both?
- 32-bit and 64-bit code should produce identical results
- Subtle bugs only appear in one mode
- Ensures portability

### What to test
- Output format and values
- Error handling
- Edge cases (large allocations, file sizes)
- Performance (should be similar or better in 64-bit)

---

## Common Pitfalls Summary

### 1. Sign Extension
```c
// BAD - signed to unsigned conversion
int i = -1;
unsigned long p = i;  // Becomes 0xFFFFFFFFFFFFFFFF, not 0x00000000FFFFFFFF

// GOOD
unsigned int i = (unsigned int)-1;  // Or use proper types
```

### 2. Pointer Arithmetic
```c
// BAD - treating pointer as integer
int *arr = malloc(100 * sizeof(int));
int index = 50;
int *elem = arr + index;  // Works, but confusing

// GOOD - use pointers
int *elem = &arr[50];
```

### 3. Array Indices
```c
// BAD - assumes long can index any array
long index = 5000000000;  // Too big for 32-bit long

// GOOD - use size_t for indices
size_t index = 5000000000;  // Works in both
```

---

## Checklist (Simplified)

- [ ] Include `<sys/types.h>` and `<inttypes.h>`
- [ ] Replace `int` with `intptr_t`/`uintptr_t` where storing pointers
- [ ] Replace `int` with `int64_t` for 64-bit values
- [ ] Fix printf format strings (use %p, %PRIx64, etc.)
- [ ] Add proper suffixes to constants (LL, UL, etc.)
- [ ] Run `lint -errchk=longptr64`
- [ ] Compile with `-m32` and `-m64`
- [ ] Test both versions produce same output

---

## Quick Reference: Type Selection Guide

| What you're storing | 32-bit type | 64-bit safe type |
|---------------------|-------------|------------------|
| Pointer | int (works) | uintptr_t |
| File offset | long | off_t or int64_t |
| Array size | long | size_t |
| Byte count | int | ssize_t or size_t |
| Fixed 32-bit value | int | int32_t |
| Fixed 64-bit value | long long | int64_t |


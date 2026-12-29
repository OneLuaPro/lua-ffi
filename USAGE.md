# lua-ffi Usage Guide

**Note for OneLuaPro Users on Windows:** Unlike on POSIX systems, standard C library functions (libc) are not automatically exported to the global namespace under Windows. Therefore, accessing them via `ffi.C` (as shown in the following sections of this document) will fail. You must explicitly load the Universal C Runtime (UCRT) using `local libc = ffi.load("ucrtbase")`, as demonstrated in this interactive example:

```lua
> ffi = require("ffi")
> ffi.cdef([[ int puts(const char *s); ]])
> ffi.C.puts("hello")
stdin:1: undefined function 'puts'
stack traceback:
        [C]: in metamethod 'index'
        stdin:1: in main chunk
        [C]: in ?
> libc = ffi.load("ucrtbase")
> libc.puts("hello")
hello
0
>
```

Please keep this in mind when testing the following examples. Simply load `libc` as shown above and replace all subsequent mentions of `ffi.C` with `libc`.

> **Tip:** If you are using an older system like Windows 7 and `ucrtbase` is not found, try loading the legacy runtime with `ffi.load("msvcrt")` instead.

## Loading the FFI Library

```lua
local ffi = require("ffi")
```

The module exports functions plus three values:

- `ffi._VERSION`
- `ffi.nullptr`
- `ffi.C`

## ffi.cdef: Declaring C Types and Functions

Use `ffi.cdef` to provide C declarations.

```lua
ffi.cdef([[ 
    struct Point {
        int x;
        int y;
    };

    typedef struct Point Point;
    typedef int (*callback_t)(int);

    int puts(const char *s);
]])
```

### What `cdef` supports

- Basic C scalar types supported by this project.
- `typedef` declarations.
- `struct` and `union` declarations (including nested/anonymous members).
- Named and anonymous `enum` declarations, including integer constant expressions.
- Packed attribute parsing (`__attribute__((packed))`).
- Struct bitfields with named members for a shared integer base type (for example `unsigned int a:3; unsigned int b:5;`).
- Function declarations and function pointer types.
- Array declarators, including flexible form `?` in type strings used by `ffi.new`.

### Notes

- Declarations are additive.
- Redefinition of known symbols is rejected.
- `cdef` is for declarations only (no function definitions).
- A `struct` or `union` with a name must be defined in `ffi.cdef`. Other functions such as
  `ffi.new` accept the name of a defined type or an anonymous definition.
- Enum definitions belong in `ffi.cdef`; type expressions may reference an enum tag
  after it has been defined.
- Enum constants accept decimal, octal and hexadecimal integer literals with
  `U`/`L`/`LL` suffixes, earlier enum constants, parentheses, arithmetic, shifts,
  comparisons, logical operators, bitwise operators and `?:`.
- On Windows every enum is stored as a 32-bit `int`, as in MSVC. Values outside of
  that range can be declared as constants, but do not fit into a variable of the enum type.
- Enum storage follows the compiler used to build lua-ffi, including
  `-fshort-enums`. The C library and lua-ffi must use matching enum ABI options.
- Enum constants outside the exact numeric range of the active Lua version are
  subject to the same integer-range or floating-point precision limits as other
  scalar cdata conversions.
- Current bitfield limits: anonymous bitfields (such as `:0`), mixed base integer types in one record, and unions with bitfields are rejected.
- Calling C functions or callbacks with by-value record types that contain bitfields is currently not supported.
- Bitfield layout follows the default Linux ABI for GCC and Clang on i686, x86-64 (LP64), ARM EABI (little-endian), AArch64 (little-endian, LP64), MIPS o32 (both endiannesses), and RISC-V64 LP64D. On Windows it follows the Microsoft layout, as used by MSVC and Intel compilers. Other target ABIs reject bitfield declarations.
- Named bitfields can be interleaved with ordinary members and used in packed structs, nested records and arrays. Access touches only the bytes occupied by the field.
- This does not support options that change the ABI of the target, such as `-mms-bitfields` on Linux, `-fpack-struct`, `-funsigned-bitfields`, or `#pragma pack`. Declarations and the C library must use the same ABI and packing attributes. Bitfield access is for ordinary memory, not volatile/MMIO access-width guarantees.
- Plain `char` uses the target compiler's signedness; `signed char` and `unsigned char` remain explicit. Integer cdata of the same base type preserves all bits when assigned to a bitfield. Lua numeric results retain Lua's usual integer range / floating-point precision limits.

### Default basic types supported

The following built-in basic C types are available by default:

void bool char short int long float double

int8_t int16_t int32_t int64_t uint8_t uint16_t uint32_t uint64_t

ino_t dev_t gid_t mode_t nlink_t uid_t off_t pid_t size_t ssize_t
useconds_t suseconds_t blksize_t blkcnt_t time_t

## Accessing C Libraries: ffi.C and ffi.load

### `ffi.C`

`ffi.C` is the object returned by the ffi module's default load of the system C library.
Use this object to access declared system C functions.

```lua
ffi.cdef([[ int puts(const char *s); ]])
ffi.C.puts("hello")
```

Enum constants are also available through `ffi.C` and every object returned by
`ffi.load`:

```lua
ffi.cdef([[
    enum {
        COLOR_RED,
        COLOR_GREEN = 4,
        COLOR_BLUE
    };
]])

assert(ffi.C.COLOR_RED == 0)
assert(ffi.C.COLOR_BLUE == 5)
```

### `ffi.load(path[, global])`

Loads a shared library and returns a library object.

```lua
local lib = ffi.load("./libdemo.so")
local lib_global = ffi.load("./libdemo.so", true)
```

- `path`: shared library path.
- `global` (optional): if true, loads with global symbol visibility.

Library object behavior:

- `lib.symbol` looks up a declared function.
- If declaration is missing: error for missing declaration.
- If declaration exists but symbol is absent in library: undefined function error.

## Creating C Values: ffi.new

Signature:

```lua
ffi.new(ct [, init])
```

`ct` can be:

- A C type string.
- A ctype object from `ffi.typeof`.

### Examples

```lua
local i = ffi.new("int", 123)
local p = ffi.new("struct Point", {1, 2})
local a = ffi.new("int[4]", {1, 2})
local b = ffi.new("int [?]", 8, {1, 2, 3})
```

Initialization semantics:

- Zero-initialized by default.
- Exactly one initializer is accepted (when provided).
- Array and struct initializers accept Lua tables.

Invalid constructions:

- `void` value creation is invalid.
- Function value creation is invalid.

## Converting Values: ffi.cast

Signature:

```lua
ffi.cast(ct, value)
```

Typical uses:

```lua
local p = ffi.cast("int *", 0x1234)
local n = ffi.cast("int", p)
```

### Function pointer cast

To create a callback function pointer, cast a Lua function:

```lua
local cb = ffi.cast("int (*)(int)", function(x)
    return x * 2
end)
```

Important behavior:

- Function pointer cast expects a Lua function.
- Callback lifetime is tracked by the resulting cdata object.

## Type Utilities

### `ffi.typeof(ct)`

Returns canonical ctype object.

```lua
local t = ffi.typeof("struct Point")
```

### `ffi.istype(ct, obj)`

Returns true if `obj` has exactly the same canonical ctype.

```lua
local p = ffi.new("int", 1)
assert(ffi.istype("int", p))
```

### `ffi.sizeof(ct)`

Returns byte size of a type or cdata value.

```lua
local sz = ffi.sizeof("struct Point")
```

### `ffi.offsetof(ct, field)`

Returns the byte offset for record fields. For a bitfield, returns the offset of its first occupied byte (one return value, without a bit offset or width).

```lua
local off = ffi.offsetof("struct Point", "y")
```

Returns `nil` when field is not found.

### `ffi.addressof(cdata)`

Returns a pointer cdata to the underlying storage.

```lua
local v = ffi.new("int", 7)
local pv = ffi.addressof(v)
pv[0] = 99
```

## Data Conversion Helpers

### `ffi.tonumber(cdata)`

Converts scalar numeric cdata to Lua number/integer.

```lua
local v = ffi.new("int", 42)
assert(ffi.tonumber(v) == 42)
```

Returns `nil` for non-numeric cdata (for example records).

### `ffi.string(cdata[, len])`

Converts char pointer/array (or raw memory with explicit length) to Lua string.

```lua
local s = ffi.new("char[16]", "hello")
assert(ffi.string(s) == "hello")
assert(ffi.string(s, 3) == "hel")
```

With explicit `len`, pointer/array/record memory can be read as bytes.

### `ffi.copy(dst, src[, len])`

Copies memory to destination cdata.

```lua
local dst = ffi.new("char[16]")
ffi.copy(dst, "abc")       -- writes NUL terminator too
ffi.copy(dst, "xyz", 2)    -- raw copy of 2 bytes
```

### `ffi.fill(dst, len[, c])`

`memset` style fill.

```lua
local buf = ffi.new("uint8_t[4]")
ffi.fill(buf, 4, 0x5a)
```

## Error Number Helper: ffi.errno

Signature:

```lua
old = ffi.errno([new_errno])
```

- Returns current `errno`.
- If argument is provided, sets `errno` and returns previous value.

```lua
local prev = ffi.errno()
ffi.errno(2)
ffi.errno(prev)
```

## Lifetime Management: ffi.gc

Attach or remove Lua finalizer for cdata.

```lua
local p = ffi.gc(ffi.C.malloc(128), ffi.C.free)
-- remove finalizer
ffi.gc(p, nil)
```

Returns the same cdata object.

## Metatypes: ffi.metatype

Associates metamethod table with a record type.

```lua
ffi.cdef([[
    struct Point { int x; int y; };
]])

local Point = ffi.metatype(ffi.typeof("struct Point"), {
    __tostring = function(self)
        return string.format("(%d,%d)", self.x, self.y)
    end,
    __index = {
        add = function(self, dx, dy)
            self.x = self.x + dx
            self.y = self.y + dy
        end,
    },
})

local p = ffi.new(Point, {1, 2})
p:add(10, 20)
```

Supported metatype hooks used by runtime:

- `__index`
- `__tostring`

## CData Behaviors and Metamethod Semantics

### Indexing and assignment

- Record cdata: `obj.field`
- Pointer/array cdata: `obj[index]`
- Pointer-to-record supports field access by name.

### Const protection

Assignment to const-qualified targets is rejected.

### Equality

- Pointer cdata compares pointer values.
- Numeric scalar cdata cannot be compared directly, not even with a Lua number. Convert
  it with `ffi.tonumber` first.
- Compare with `ffi.nullptr` to find null pointers. A comparison with `nil` is always
  `false`, because Lua does not ask the module when the types are different.

### Calling function cdata

Declared C functions become callable cdata values.

```lua
ffi.cdef([[ int puts(const char *s); ]])
ffi.C.puts("hi")
```

Vararg declarations are supported.

### Length operator

`#cdata` is supported for arrays and returns element count.

## Threads and Lanes

Several Lua states can use the module at the same time, each in its own thread, for
example with [Lua Lanes](https://github.com/LuaLanes/lanes).

- Every lane loads the module itself with `require("ffi")` and has its own declarations.
  What was declared with `ffi.cdef` in one lane is unknown in the others.
- The C functions that are called must be thread-safe themselves.

```lua
local lanes = require("lanes").configure()

local function worker(id)
    local ffi = require("ffi")
    ffi.cdef("struct result { int id; double value; };")
    local r = ffi.new("struct result", { id, id / 2 })
    return r.value
end

local lane = lanes.gen("*", worker)(5)
print(lane[1])   -- 2.5
```

## Exported Variables

### `ffi._VERSION`

Version string.

### `ffi.nullptr`

Canonical null pointer cdata.

Example null comparison:

```lua
assert(ffi.nullptr == ffi.cast("void *", nil))
```

## Example

```lua
local ffi = require("ffi")

ffi.cdef([[
    struct student {
        int age;
        char name[0];
    };

    void *malloc(size_t size);
    void free(void *ptr);

    int printf(const char *format, ...);
]])

local p = ffi.gc(ffi.C.malloc(ffi.sizeof("struct student") + 32), ffi.C.free)
local st = ffi.new("struct student *", p)

st.age = 18
ffi.copy(st.name, "alice")

ffi.C.printf("name=%s age=%d\n", st.name, st.age)
```

On Windows load `msvcrt` instead of `ucrtbase` for this example, because `ucrtbase` does
not export `printf`.

## Differences from LuaJIT

The functions have the same names as in the `ffi` module of LuaJIT, but lua-ffi supports
only a part of its abilities. Libraries written for LuaJIT often need changes.

| LuaJIT | lua-ffi |
| --- | --- |
| `p + 1`, `p2 - p1`, `p1 < p2` with pointers | Not available, use an index: `p[1]` |
| Arithmetic with `int64_t` and other scalar cdata | Not available, use `ffi.tonumber(x)`. Results of C functions and fields of records are Lua numbers already. |
| `tonumber(cdata)` | Returns `nil`, use `ffi.tonumber(cdata)` |
| `ptr == nil` for null pointers | Always `false`, use `ptr == ffi.nullptr` |
| `Point(1, 2)`, `ffi.new("int[3]", 1, 2, 3)` | One table as initializer: `ffi.new("struct Point", {1, 2})` |
| `struct node { struct node *next; };` and structs that are only declared | Not available, use `void *` for the pointer |
| Function pointers as fields of a struct | Declare a `typedef` for the pointer first |
| Calling a function pointer from Lua | Not available, function pointers can only be passed to C |
| Repeated declaration of the same function | Is an error, call `ffi.cdef` only once |
| `int[2][3]`, `static const`, `extern`, `__stdcall` | Not available |
| `uintptr_t`, `intptr_t`, `wchar_t` | Not available, on 64-bit Windows use `uint64_t`, `int64_t`, `uint16_t` |
| All metamethods in `ffi.metatype` | Only `__index` and `__tostring` |
| `ffi.os`, `ffi.arch`, `ffi.abi`, `ffi.alignof` | Not available |

Only lua-ffi has `ffi.addressof`, `ffi.tonumber`, `ffi.nullptr` and the operator `#` for
arrays.

## Common Pitfalls

- Declare before use: function calls require matching `cdef` prototypes.
- Keep callbacks alive: store callback cdata as long as C may call it.
- Be explicit with ownership: use `ffi.gc` for allocated memory.
- Use the correct `ffi.string` form:
  - no length for NUL-terminated char buffers,
  - with length for raw bytes.
- Use canonical types when checking with `ffi.istype`.

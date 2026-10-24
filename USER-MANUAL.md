# pfforth Manual

> **Version:** 3.0  
> **Platform:** iPad (a-Shell, Jupyter notebook), iPhone, Mac, PC, any system with Python 3.9+, (Unihiker, ESP32-S3, MilkV, RP Pico) — at least 1 MB of memory.  
> Some platforms require the MicroPython version.

---

## Table of Contents

### Part 1 — Fundamentals
- [1. Introduction](#1-introduction)
  - [1.1 What is pfforth?](#11-what-is-pfforth)
  - [1.2 Core Forth concepts](#12-core-forth-concepts)
  - [1.3 Differences from standard Forth](#13-differences-from-standard-forth)
  - [1.4 The REPL](#14-the-repl)
  - [1.5 Loading files and vocabularies](#15-loading-files-and-vocabularies)
  - [1.6 Persistence](#16-persistence)
- [2. DSL Mode — using pfforth from Python](#2-dsl-mode--using-pfforth-from-python)
  - [2.1 Creating and initializing](#21-creating-and-initializing)
  - [2.2 Executing Forth code](#22-executing-forth-code)
  - [2.3 Working with the stack](#23-working-with-the-stack)
  - [2.4 Chaining operations](#24-chaining-operations)
  - [2.5 Defining words and variables from Python](#25-defining-words-and-variables-from-python)
  - [2.6 Variables shared between Python and Forth](#26-variables-shared-between-python-and-forth)
  - [2.7 Accessing any Forth word](#27-accessing-any-forth-word)
- [3. Core words](#3-core-words)
  - [3.1 Data stack](#31-data-stack)
  - [3.2 Double stack](#32-double-stack)
  - [3.3 Return stack](#33-return-stack)
  - [3.4 Arithmetic](#34-arithmetic)
  - [3.5 Advanced mathematics](#35-advanced-mathematics)
  - [3.6 Comparison](#36-comparison)
  - [3.7 Logic and bits](#37-logic-and-bits)
  - [3.8 Memory and cells](#38-memory-and-cells)
  - [3.9 Variables, constants and values](#39-variables-constants-and-values)
  - [3.10 Local variables](#310-local-variables)
  - [3.11 Defining words](#311-defining-words)
  - [3.12 Control flow](#312-control-flow)
  - [3.13 Exceptions](#313-exceptions)
  - [3.14 Deferred words](#314-deferred-words)
  - [3.15 Basic input and output](#315-basic-input-and-output)
  - [3.16 Printing and formatting](#316-printing-and-formatting)
  - [3.17 Strings and conversion](#317-strings-and-conversion)
  - [3.18 Files](#318-files)
  - [3.19 Directory system](#319-directory-system)
  - [3.20 Inspection and meta-words](#320-inspection-and-meta-words)
  - [3.21 Python interoperability](#321-python-interoperability)

### Part 2 — Vocabularies (IMPORT)
- [4. IMPORT System](#chapter-4--import-system)
  - [4.1 How IMPORT works](#41-how-import-works)
  - [4.2 Vocabulary management words](#42-vocabulary-management-words)
- [5. WiFi Vocabulary](#chapter-5--wifi-vocabulary)
  - [5.1 Network utilities](#51-network-utilities)
  - [5.2 TCP and UDP sockets](#52-tcp-and-udp-sockets)
  - [5.3 HTTP](#53-http)
  - [5.4 MQTT](#54-mqtt)
  - [5.5 Opening URLs and browser](#55-opening-urls-and-browser)
- [6. Math Vocabulary](#chapter-6--math-vocabulary)
  - [6.1 Vectors and matrices — literals](#61-vectors-and-matrices--literals)
  - [6.2 Vector and matrix variables](#62-vector-and-matrix-variables)
  - [6.3 Vector operations](#63-vector-operations)
  - [6.4 Matrix operations](#64-matrix-operations)
  - [6.5 Advanced linear algebra](#65-advanced-linear-algebra)
  - [6.6 Scalar-vector and scalar-matrix operations](#66-scalar-vector-and-scalar-matrix-operations)
- [7. Camera Vocabulary](#chapter-7--camera-vocabulary)
  - [7.1 Opening and closing](#71-opening-and-closing)
  - [7.2 Frame capture](#72-frame-capture)
  - [7.3 Display](#73-display)
  - [7.4 Motion and person analysis](#74-motion-and-person-analysis)
  - [7.5 Region of interest (ROI)](#75-region-of-interest-roi)
  - [7.6 Recorded video — navigation and saving](#76-recorded-video--navigation-and-saving)
- [8. AI Vocabulary](#chapter-8--ai-vocabulary)
  - [8.1 Global state and explanation mode](#81-global-state-and-explanation-mode)
  - [8.2 DATA module](#82-data-module--data-preparation)
  - [8.3 PATTERN module](#83-pattern-module--exploratory-analysis)
  - [8.4 MODEL module](#84-model-module--training-and-evaluation)
  - [8.5 VISION module](#85-vision-module--image-analysis)
  - [8.6 TEXT module](#86-text-module--text-processing)
  - [8.7 AUDIO module](#87-audio-module--audio-analysis)
- [9. Auxiliary vocabularies](#chapter-9--auxiliary-vocabularies)
  - [9.1 Strings](#91-strings-codestrings)
  - [9.2 Extended memory](#92-extended-memory-codememory)
  - [9.3 Double return stack](#93-double-return-stack-codestack)
  - [9.4 Extended Python](#94-extended-python-codepython)
  - [9.5 System tools](#95-system-tools-codetools)
  - [9.6 Utilities](#96-utilities-codeutils)
  - [9.7 Christmas](#97-christmas-codenavidad)

### Part 3 — Scripts, demos and advanced programming
- [10. Persistence — SAVE, LOAD and lsforth](#chapter-10--persistence)
- [11. The actor model](#chapter-11--the-actor-model)
  - [11.1 Concepts: actors, messages, queues](#111-concepts-actors-messages-queues)
  - [11.2 Phase 1 — Essential primitives](#112-phase-1--essential-primitives)
  - [11.3 Phase 2 — Advanced messaging and supervision](#113-phase-2--advanced-messaging-and-supervision)
  - [11.4 Phase 3 — Distributed actors](#114-phase-3--distributed-actors)
  - [11.5 High-level Forth helpers](#115-high-level-forth-helpers)
  - [11.6 Centralized logger](#116-centralized-logger)
  - [11.7 Watchdog — automatic supervision](#117-watchdog--automatic-supervision)
  - [11.8 NTP and synchronized time](#118-ntp-and-synchronized-time)
- [12. Example Forth scripts](#chapter-12--example-forth-scripts)
  - [12.1 actors.fth — actor examples](#121-actorsfth)
  - [12.2 actor-camara.fth — camera actor with detection](#122-actor-camarafth)
  - [12.3 demo-video.fth — recorded video analysis](#123-demo-videofth)
  - [12.4 actor-system-demo.fth — multi-actor system](#124-actor-system-demofth)
  - [12.5 actor-distributed-demo.fth — distributed demo](#125-actor-distributed-demofth)
  - [12.6 iss.fth — Space Station position](#126-issfth)
  - [12.7 cirbuf.fth — circular buffer](#127-cirbuffth)
  - [12.8 vision, text, audio modules](#128-vision-text-and-audio-modules)
- [13. Network demos](#chapter-13--network-demos)
  - [13.1 wifi-stream.fth — camera streaming to browser](#131-wifi-streamfth)
  - [13.2 wifi-send.fth — TCP file and text transfer](#132-wifi-sendfth)

---

## 1. Introduction

### 1.1 What is pfforth?

pfforth is a Forth interpreter and compiler written entirely in Python.
It is designed to work in environments where other Forths cannot be installed
easily, such as the iPad with a-Shell, as well as Mac, Raspberry Pi and any
system with Python 3.9 or higher.

Its goal is to provide a complete and extensible Forth environment without
relying on native code or C compilers. The entire system is written in pure
Python, which makes it easy to add new words, integrate Python libraries, and
debug the internal behavior.

### 1.2 Core Forth concepts

Forth is a language based on a **data stack**. Instead of writing expressions
with parentheses like `(3 + 4) * 2`, in Forth you push the operands first and
then apply the operation:

```
3 4 + 2 *   → result: 14
```

Each value you write (number, string) is **pushed** onto the stack. Words
(functions) **consume** values from the stack and may leave results.

**Data stack:** stores the values the program works with.

**Dictionary:** collection of all known words. It can be extended by defining
new words with `: name ... ;`.

**Compilation vs execution:** when pfforth encounters `:`, it enters
compilation mode and saves the word sequence. When it encounters `;` it
returns to execution mode. `immediate` words execute even during compilation.

**Stack effect notation:** each word is documented with the convention
`( before -- after )` describing the values it consumes (left) and
the values it leaves (right). Example: `+  ( n1 n2 -- sum )`.

### 1.3 Differences from standard Forth

pfforth is compatible with most ANS/ISO standard Forth, but has important
differences worth knowing:

**Unlimited cell size**  
Numbers are Python integers with arbitrary precision. There is no overflow
or 32/64-bit limit.

**Native floating-point numbers**  
pfforth accepts numbers like `3.14` or `1.5e-3` directly on the stack without
special words. There is no separate float stack.

```
3.14 2.0 *  .    → 6.28
```

**Simulated 64 KB memory**  
The words `@`, `!`, `here`, `allot`, etc. operate on a Python 64 KB memory
space (byte array). They do not access the real process memory. This ensures
safety in environments like a-Shell.

**Extension via Python vocabularies**  
With `IMPORT code/name` you load Python modules that add new words to the
dictionary. This allows integrating OpenCV, requests, numpy, etc.

**Inline Python blocks**  
In `.fth` files loaded with `LOAD`, you can include Python blocks:

```forth
py{
resultado = 2 ** 10
forth.stack.append(resultado)
}py
.    → 1024
```

**Strings as Python objects**  
Strings are native Python objects, not byte strings in memory.
`s" hello"` pushes the string directly onto the stack.

**No BLOCK**  
The standard Forth numbered block system is not implemented.
The normal file system is used with `LOAD` and `SAVE`.

### 1.4 The REPL

When you run pfforth the `OK>` prompt appears. Here you can type any
Forth expression and it executes when you press Enter.

```
OK> 3 4 + .
7
OK> : square ( n -- n^2 ) dup * ;
OK> 5 square .
25
OK>
```

When defining a word with `:`, the prompt changes to `CODE>` to indicate
that compilation mode is active:

```
OK> : example
CODE>   42 .
CODE> ;
OK>
```

**Inspection commands available in the REPL:**

| Word | Effect |
|------|--------|
| `WORDS` | Lists all words in the dictionary |
| `SEE name` | Shows the definition of a word |
| `HELP` | Shows general help |
| `.S` | Shows the current stack contents without consuming them |
| `DEFINITIONS` | Lists user-defined words |

### 1.5 Loading files and vocabularies

**Loading a Forth file:**
```forth
s" path/to/file" LOAD
```
The file must contain valid Forth code. Comments are written
with `\` (rest of line) or between `( parentheses )`.

**Importing a Python vocabulary:**
```forth
IMPORT code/camera
IMPORT code/wifi
IMPORT code/ai
```
Each vocabulary adds a set of new words to the dictionary.
Multiple vocabularies can be imported in the same session.

**Recommended order:**
```forth
IMPORT code/camera          \ load vocabulary first
s" wifi-stream" LOAD        \ then scripts that use it
```

### 1.6 Persistence

pfforth lets you save your own definitions to a file and reload them in
later sessions.

```forth
\ Save current definitions
s" my-words" SAVE

\ Load in another session
s" my-words" LOAD
```

The file is saved with the `.fth` extension. Only user-defined words are
saved; imported vocabularies must be re-imported each session.

---

## 2. DSL Mode — using pfforth from Python

pfforth can be used as a library from Python code via the `InteractiveForth`
class. This allows integrating Forth into Python scripts, Jupyter notebooks or
any application, with a chainable, fluent API.

### 2.1 Creating and initializing

```python
from pfforth import InteractiveForth

f = InteractiveForth()
```

The instance starts no interactive loop. It is silent by default
and ready to receive instructions from Python.

### 2.2 Executing Forth code

```python
# Execute one or more words
f.execute('3 4 + .')        # prints: 7

# Define words
f.execute(': square dup * ;')

# Execute defined words
f.execute('5 square .')     # prints: 25

# run() is a synonym for execute()
f.run('9 square .')         # prints: 81
```

### 2.3 Working with the stack

```python
# Push values from Python
f.push(10, 20)              # stack: [10, 20]
f(30)                       # calling the object also pushes: [10, 20, 30]

# Read the top without consuming
f.peek()                    # → 30  (stack unchanged)

# Consume the top
f.pop()                     # → 30  (stack: [10, 20])

# Empty the stack
f.clear()
```

### 2.4 Chaining operations

All operation methods return `self`, enabling chained calls without
intermediate variables:

```python
# 3 + 4, print result
f.push(3).push(4).add().dot()       # prints: 7

# (7 * 8) - 1, get result in Python
result = f.push(7).push(8).mul().push(1).sub().pop()
print(result)                       # → 55

# Calculate and leave on stack for further operations
f.push(5).dup().mul()               # stack: [25]
f.push(2).div().dot()               # prints: 12
```

**Available stack methods:**

| Method | Forth equivalent |
|--------|-----------------|
| `dup()` | `dup` |
| `drop()` | `drop` |
| `swap()` | `swap` |
| `over()` | `over` |
| `rot()` | `rot` |
| `nip()` | `nip` |
| `tuck()` | `tuck` |
| `pick()` | `pick` |
| `roll()` | `roll` |
| `depth()` | `depth` |
| `clear()` | `clear` |
| `two_dup()` | `2dup` |
| `two_drop()` | `2drop` |
| `two_swap()` | `2swap` |
| `two_over()` | `2over` |

**Arithmetic methods:**

| Method | Forth equivalent |
|--------|-----------------|
| `add()` / `plus()` | `+` |
| `sub()` / `minus()` | `-` |
| `mul()` / `mult()` | `*` |
| `div()` | `/` |
| `mod()` | `mod` |
| `divmod()` | `/mod` |
| `abs_()` | `abs` |
| `negate()` | `negate` |
| `min_()` | `min` |
| `max_()` | `max` |
| `power()` | `**` |
| `sin()` | `sin` |
| `cos()` | `cos` |

### 2.5 Defining words and variables from Python

```python
# Define a word
f.define('triple', 'dup dup + +')
f.push(7).triple().dot()            # prints: 21

# Create a variable with initial value
f.var('counter', 0)
f.get_var('counter')                # → 0
f.set_var('counter', 42)
f.get_var('counter')                # → 42

# Create a constant
f.const('MAX', 100)
f.execute('MAX .')                  # prints: 100

# Create a value
f.value('threshold', 5)
```

### 2.6 Variables shared between Python and Forth

pfforth provides two mechanisms for sharing data between Python and Forth:

**`f.shared` — bidirectional bridge dictionary**

```python
# Write from Python, read from Forth
f.shared['temperature'] = 23.5
f.execute('s" temperature" py-var@ .')   # prints: 23.5 (requires IMPORT code/python)
```

```forth
\ Write from Forth, read from Python
42 s" result" py-var!
```
```python
f.shared['result']                       # → 42
```

**`f.variables` / `get_var` / `set_var` — native Forth variables**

```python
f.execute('variable counter')
f.set_var('counter', 10)
f.execute('counter @ .')                # prints: 10
f.get_var('counter')                    # → 10
```

The difference: `f.shared` is an explicit bridge accessible from Forth with
`py-var!` and `py-var@`. `f.variables` gives direct access to variables
declared with `variable` in the Forth dictionary.

### 2.7 Accessing any Forth word

Thanks to `__getattr__`, any word in the Forth dictionary is accessible
as a Python method. If the word needs arguments, pass them as parameters:

```python
f.words()                    # equivalent to executing WORDS
f.see('square')              # equivalent to SEE square
f.list_words()               # lists the dictionary
f.cls()                      # clears the screen
f.help()                     # shows help
f.measure('square')          # measures execution time
```

---

## 3. Core words

This section documents all primitive words available without importing
any vocabulary. Each entry includes the stack effect and a usage example.

The notation `( before -- after )` describes the values consumed (before the
dash) and the values left (after). The top of stack is on the right.

---

### 3.1 Data stack

**`dup`** `( n -- n n )`  
Duplicates the top of stack.
```forth
5 dup .s    → stack: 5 5
```

**`?dup`** `( n -- n n | 0 )`  
Duplicates the top only if it is non-zero.
```forth
0 ?dup .s   → stack: 0
3 ?dup .s   → stack: 3 3
```

**`drop`** `( n -- )`  
Discards the top of stack.
```forth
1 2 3 drop .s   → stack: 1 2
```

**`swap`** `( n1 n2 -- n2 n1 )`  
Swaps the top two values.
```forth
1 2 swap .s   → stack: 2 1
```

**`over`** `( n1 n2 -- n1 n2 n1 )`  
Copies the second value on top.
```forth
1 2 over .s   → stack: 1 2 1
```

**`rot`** `( n1 n2 n3 -- n2 n3 n1 )`  
Moves the third value to the top.
```forth
1 2 3 rot .s   → stack: 2 3 1
```

**`-rot`** `( n1 n2 n3 -- n3 n1 n2 )`  
Inverse of `rot`. Moves the top to the third position.
```forth
1 2 3 -rot .s   → stack: 3 1 2
```

**`nip`** `( n1 n2 -- n2 )`  
Removes the second value (equivalent to `swap drop`).
```forth
1 2 nip .s   → stack: 2
```

**`tuck`** `( n1 n2 -- n2 n1 n2 )`  
Inserts a copy of the top below the second value (equivalent to `swap over`).
```forth
1 2 tuck .s   → stack: 2 1 2
```

**`pick`** `( ... n -- ... element )`  
Copies the element at position n (0 = top).
```forth
10 20 30 1 pick .s   → stack: 10 20 30 20
```

**`roll`** `( ... n -- ... )`  
Moves to the top the element at position n, removing it from its original position.
```forth
10 20 30 2 roll .s   → stack: 20 30 10
```

**`depth`** `( -- n )`  
Pushes the number of elements on the stack.
```forth
1 2 3 depth .   → 3
```

---

### 3.2 Double stack

Operations equivalent to the above but working with pairs of values.

**`2dup`** `( n1 n2 -- n1 n2 n1 n2 )`
```forth
3 4 2dup .s   → stack: 3 4 3 4
```

**`2drop`** `( n1 n2 -- )`
```forth
1 2 3 4 2drop .s   → stack: 1 2
```

**`2swap`** `( n1 n2 n3 n4 -- n3 n4 n1 n2 )`
```forth
1 2 3 4 2swap .s   → stack: 3 4 1 2
```

**`2over`** `( n1 n2 n3 n4 -- n1 n2 n3 n4 n1 n2 )`
```forth
1 2 3 4 2over .s   → stack: 1 2 3 4 1 2
```

---

### 3.3 Return stack

The return stack is a secondary stack that Forth uses internally to manage
word calls. It can be used temporarily to store values, but they must be
restored before the word ends.

**`>r`** `( n -- ) (R: -- n )`  
Moves the top of the data stack to the return stack.

**`r>`** `( -- n ) (R: n -- )`  
Moves the top of the return stack to the data stack.

**`r@`** `( -- n ) (R: n -- n )`  
Copies the top of the return stack without consuming it.

```forth
: example ( a b -- a+b a*b )
  over >r      \ save a on return stack
  *            \ compute a*b
  r> swap      \ recover a, reorder
  over + ;     \ compute a+b

\ Simpler and more common: save a value while operating
: sum-with-offset ( n offset -- result )
  >r           \ save offset
  dup *        \ n^2
  r> + ;       \ add offset
```

**`2>r`** `( n1 n2 -- ) (R: -- n1 n2 )`  
Moves a pair of values to the return stack. Requires `IMPORT code/stack`.

**`2r>`** `( -- n1 n2 ) (R: n1 n2 -- )`  
Retrieves a pair from the return stack. Requires `IMPORT code/stack`.

**`2r@`** `( -- n1 n2 ) (R: n1 n2 -- n1 n2 )`  
Copies a pair from the return stack. Requires `IMPORT code/stack`.

---

### 3.4 Arithmetic

**`+`** `( n1 n2 -- sum )`  
```forth
3 4 + .   → 7
```

**`-`** `( n1 n2 -- difference )`  
```forth
10 3 - .   → 7
```

**`*`** `( n1 n2 -- product )`  
```forth
6 7 * .   → 42
```

**`/`** `( n1 n2 -- quotient )`  
Integer division (or float if either operand is a float).
```forth
10 3 / .    → 3
10.0 3 / .  → 3.3333...
```

**`/mod`** `( n1 n2 -- remainder quotient )`  
Leaves remainder and quotient on the stack.
```forth
10 3 /mod . .   → 1 3   (remainder=1, quotient=3)
```

**`mod`** `( n1 n2 -- remainder )`  
```forth
10 3 mod .   → 1
```

**`1+`** `( n -- n+1 )`  
```forth
5 1+ .   → 6
```

**`1-`** `( n -- n-1 )`  
```forth
5 1- .   → 4
```

**`2*`** `( n -- n*2 )`  
Left bit shift (multiplication by 2).

**`2/`** `( n -- n/2 )`  
Right bit shift (integer division by 2).

**`**`** `( n exp -- n^exp )`  
Power.
```forth
2 10 ** .   → 1024
```

**`abs`** `( n -- |n| )`  
Absolute value.
```forth
-7 abs .   → 7
```

**`negate`** `( n -- -n )`  
Changes the sign.
```forth
5 negate .   → -5
```

**`max`** `( n1 n2 -- maximum )`  
```forth
3 7 max .   → 7
```

**`min`** `( n1 n2 -- minimum )`  
```forth
3 7 min .   → 3
```

---

### 3.5 Advanced mathematics

Mathematical functions available without importing any vocabulary.

**`sqrt`** `( n -- root )`  
```forth
9 sqrt .   → 3.0
```

**`sin`** `( n -- sine )`  Angle in radians.  
**`cos`** `( n -- cosine )`  
**`tan`** `( n -- tangent )`  
**`asin`** `( n -- arcsine )`  
**`acos`** `( n -- arccosine )`  
**`atan`** `( n -- arctangent )`  

**`exp`** `( n -- e^n )`  
**`ln`** `( n -- natural_log )`  
**`log`** `( n -- base10_log )`  

**`floor`** `( n -- lower_integer )`  
**`ceil`** `( n -- upper_integer )`  
**`round`** `( n -- rounded )`  

**`pi`** `( -- π )`  Pushes the value of π (3.14159...).  
**`e`** `( -- e )`   Pushes Euler's number e (2.71828...).

**`lshift`** `( n bits -- n<<bits )`  Left bit shift.  
**`rshift`** `( n bits -- n>>bits )`  Right bit shift.

```forth
\ Example: calculate the hypotenuse
: hypotenuse ( a b -- h )
  dup * swap dup * + sqrt ;

3 4 hypotenuse .   → 5.0
```

---

### 3.6 Comparison

All comparisons return `-1` (true) or `0` (false).

**`=`** `( n1 n2 -- flag )`  Equality.  
**`<>`** `( n1 n2 -- flag )`  Inequality.  
**`<`** `( n1 n2 -- flag )`  Less than.  
**`>`** `( n1 n2 -- flag )`  Greater than.  
**`<=`** `( n1 n2 -- flag )`  Less than or equal.  
**`>=`** `( n1 n2 -- flag )`  Greater than or equal.  

**`0=`** `( n -- flag )`  True if n is zero.  
**`0<`** `( n -- flag )`  True if n is negative.  
**`0>`** `( n -- flag )`  True if n is positive.  

```forth
5 3 >  .   → -1  (true)
5 5 <> .   →  0  (false)
0 0= .     → -1  (true)
```

---

### 3.7 Logic and bits

Operate at bit level on integers.

**`and`** `( n1 n2 -- n1&n2 )`  
**`or`**  `( n1 n2 -- n1|n2 )`  
**`xor`** `( n1 n2 -- n1^n2 )`  
**`invert`** / **`not`** `( n -- ~n )`  Bitwise complement.

```forth
\ Logical use (with flags -1/0)
-1 0 and .    →  0
-1 -1 and .   → -1

\ Bitwise use
0b1010 0b1100 and .   →  8   (0b1000)
0b1010 0b1100 or  .   → 14   (0b1110)
```

---

### 3.8 Memory and cells

pfforth has a 64 KB memory space managed internally.
Memory words operate on this simulated space.

**`@`** `( addr -- n )`  
Reads a value (cell) from the memory address.

**`!`** `( n addr -- )`  
Writes a value to the memory address.

**`c@`** `( addr -- byte )`  
Reads a byte from the address.

**`c!`** `( byte addr -- )`  
Writes a byte to the address.

**`+!`** `( n addr -- )`  
Adds n to the value stored at addr.
```forth
variable counter
5 counter !       \ store 5
3 counter +!      \ add 3
counter @ .       → 8
```

**`?`** `( addr -- )`  
Reads and prints the value at addr (equivalent to `@ .`).
```forth
counter ?   → 8
```

**`here`** `( -- addr )`  
Address of the next free byte in memory space.

**`allot`** `( n -- )`  
Reserves n bytes by advancing the `here` pointer.

**`buffer`** `( n -- addr )`  
Reserves n bytes and leaves the starting address on the stack.

**`cells`** `( n -- bytes )`  
Converts n cells to bytes (for size calculations).

**`cell+`** `( addr -- addr+cell )`  
Advances an address by one cell.

**`,`** `( n -- )`  
Stores n at `here` and advances the pointer.

**`c,`** `( byte -- )`  
Stores a byte at `here` and advances the pointer.

**`fill`** `( addr n byte -- )`  
Fills n bytes from addr with the byte value.

**`erase`** `( addr n -- )`  
Fills n bytes from addr with zeros.

**`move`** `( src dst n -- )`  
Copies n bytes from src to dst (handles forward overlap).

**`cmove`** `( src dst n -- )`  
Copies n bytes from src to dst (ascending direction).

**`cmove>`** `( src dst n -- )`  
Copies n bytes from src to dst (descending direction, for overlaps).

**`place`** `( src len dst -- )`  
Copies a string of length len from src to dst.

**`count`** `( addr -- addr+1 len )`  
Reads the length byte stored at addr and advances the address.

**`pad`** `( -- addr )`  
Address of a general-purpose temporary buffer.

**`dump`** / **`mem`** `( addr n -- )`  
Shows n bytes from addr in hexadecimal format.

```forth
\ Example: manual work buffer
100 buffer my-buf    \ reserve 100 bytes
42 my-buf !          \ store 42 at start
my-buf @ .           → 42
my-buf 100 0 fill    \ clear the buffer
```

**`m@`** / **`m!`** / **`mc@`** / **`mc!`**  
Equivalent versions of `@`, `!`, `c@`, `c!` for the simulated memory space
when explicit distinction is needed.

**`store-string`** `( string addr -- )`  
Saves a Python string into pfforth's memory space starting at the given address.
The in-memory format is: length (1 byte) followed by the string bytes (ASCII).
Prints a confirmation message.
```forth
s" Hello" 100 store-string   \ stores "Hello" at addr 100
```

**`load-string`** `( addr -- string )`  
Reads a string previously saved with `store-string` from the given address
and leaves it as a Python string on the stack.
```forth
100 load-string type   → Hello
```

These two words are a high-level alternative to `s>mem` / `mem>s`
for storing and retrieving complete strings in memory space.

---

### 3.9 Variables, constants and values

**`variable name`**  
Creates a variable with initial value 0. Access it with `name @` and
modify it with `value name !`.
```forth
variable x   \ variables can also hold strings
10 x !
x @ .   → 10
```

**`constant name`**  
Creates a constant. Invoking it pushes its value.
```forth
42 constant answer   \ constants can also hold strings
answer .   → 42
```

**`value name`**  
Similar to `constant` but its value can be changed with `to`.
```forth
0 value temperature
25 to temperature
temperature .   → 25
```

---

### 3.10 Local variables

Local variables allow you to assign names to a word's arguments without
manually manipulating the stack with `dup`, `swap`, `over`, etc.
They are private to each invocation of the word and are destroyed when it ends.

#### Declaration

Inside a definition, write `{ name1 name2 -- }` right after the word name
(or at any point before using them). Names are separated by spaces.
The `--` and `}` close the declaration.

```forth
: hypotenuse { a b -- }
  a a * b b * + sqrt ;

3 4 hypotenuse .   → 5.0
```

When entering the word, values are taken from the stack **in reverse order**:
the last declared name receives the top of stack.

```
stack before call:  ... 3  4
{ a b -- }  →  b = 4  (top),  a = 3
```

The `--` separator is conventional (same as in stack effects) and can be
omitted or replaced with `---`. Everything inside `{ }` that doesn't start
with `-` is treated as a local variable name.

#### Reading

Once declared, local variables are used like any other word: writing their
name pushes them onto the stack.

```forth
: cube { n -- }
  n n n * * ;

5 cube .   → 125
```

#### Writing with `to`

To change the value of a local variable inside the same word, use `to`:

```forth
: countdown { n -- }
  begin
    n . cr
    n 1 - to n
    n 0 =
  until ;

5 countdown
\ prints: 5 4 3 2 1
```

#### Locals and return stack

Local variables are automatic: no need to save or restore them with
`>r` / `r>`. They are more readable than direct stack manipulation and
have no significant additional cost.

```forth
\ Without locals — hard to read
: distance-sq   ( x1 y1 x2 y2 -- d^2 )
  rot - dup *    ( x1 y1 dx -- dx^2 )
  -rot - dup *   ( dx^2 dy^2 )
  + ;

\ With locals — immediately clear
: distance-sq { x1 y1 x2 y2 -- }
  x2 x1 - dup *
  y2 y1 - dup *
  + ;

1 1 4 5 distance-sq .   → 25
```

#### Multiple locals

There is no limit on the number of local variables per word.

```forth
: statistics { min max sum n -- }
  \ min, max and sum initialized from stack
  \ n = number of elements
  ." Min: " min .  cr
  ." Max: " max .  cr
  ." Mean: " sum n / . cr ;

2 9 42 5 statistics
\ Min: 2
\ Max: 9
\ Mean: 8
```

#### Locals in loops

Local variables are accessible inside any control structure within the
same word:

```forth
: sum-range { from to -- }
  0 >r
  to from do
    r> i + >r
  loop
  r> ;

1 10 sum-range .   → 55   (1+2+...+10)
```

---

### 3.11 Defining words

**`: name ... ;`**  
Defines a new word.
```forth
: greeting ." Hello, pfforth!" cr ;
greeting   → Hello, pfforth!
```

**`immediate`**  
Marks the last defined word as immediate: it executes during the
compilation of other words, not when called.
```forth
: now immediate ... ;
```

**`recurse`**  
Recursively calls the word being defined (inside `: ... ;`
you cannot use the word's own name because it is not yet in the dictionary).
```forth
: factorial ( n -- n! )
  dup 1 <= if drop 1 exit then
  dup 1- recurse * ;

5 factorial .   → 120
```

**`postpone name`**  
In an immediate word, instead of executing `name` during compilation,
it compiles it into the word being built.

**`create name`**  
Creates a dictionary entry with no execution body.

**`does>`**  
Defines the run-time behavior of a word created with `create`.
Allows building custom data structures.
```forth
\ Example: integer array
: array ( n -- )
  create allot
  does> + ;

5 cells array my-array
42 my-array 2 cells + !    \ store 42 at position 2
my-array 2 cells + @ .     → 42
```

**`:noname`**  
Defines an anonymous word and leaves its address (xt) on the stack.
```forth
:noname ." anonymous" cr ; execute
```

**`'`** `( -- xt )`  
Gets the execution token (xt) of the following word.
```forth
' square execute   \ executes square
```

**`execute`** `( xt -- )`  
Executes the word whose xt is on top of the stack.

**`forget name`**  
Removes a word from the dictionary along with all subsequently defined ones.
```forth
: temp 99 . ;
forget temp
```

**`[`**  
Enters interpretation mode inside a definition. Words that follow
execute immediately rather than being compiled. Used to compute values
at compile time.

**`]`**  
Returns to compilation mode. Used together with `[` to close the
interpretation block and resume compilation.

```forth
\ Calculate a value at compile time and save it as a literal
: tau   [ 2 pi * ] literal ;
tau .   → 6.283185307179586

\ Equivalent to defining a constant computed only once
: bytes-per-kb  [ 1024 ] literal ;
```

The `[ ... ]` pair is the standard way to execute Forth code during
word compilation. The result left on the stack is captured with
`literal` to be pushed at run time.

---

### 3.12 Control flow

#### Conditionals

**`if ... then`**  
Executes the block if the top of stack is true (non-zero).
```forth
: positive? ( n -- )
  0 > if ." positive" cr then ;
```

**`if ... else ... then`**
```forth
: sign ( n -- )
  0 > if ." positive" else ." not positive" then cr ;
```

#### Counted loops

**`do ... loop`** `( limit start -- )`  
Executes the body with index `i` from start to limit-1.
```forth
5 0 do i . loop   → 0 1 2 3 4
```

**`do ... +loop`** `( limit start -- )`  
Like `do/loop` but the increment is on the stack.
```forth
10 0 do i . 2 +loop   → 0 2 4 6 8
```

**`i`** `( -- current_index )`  Index of the innermost loop.  
**`j`** `( -- index )`  Index of the second loop (nested loops).  
**`k`** `( -- index )`  Index of the third loop.  

**`leave`**  
Exits the current `do/loop` immediately.
```forth
10 0 do
  i 5 = if leave then
  i .
loop
\ prints: 0 1 2 3 4
```

#### Indefinite loops

**`begin ... until`**  
Repeats until the top of stack is true.
```forth
0 begin
  dup . 1+
  dup 5 =
until drop
\ prints: 0 1 2 3 4
```

**`begin ... again`**  
Infinite loop. Exit with `exit` or `leave`.

**`begin ... while ... repeat`**  
Repeats while the top of stack is true.
```forth
0 begin
  dup 5 < while
  dup . 1+
repeat drop
\ prints: 0 1 2 3 4
```

#### Multiple selection

**`case ... endcase`**  
Selection among multiple cases.
```forth
: day ( n -- )
  case
    1 of ." Monday"    endof
    2 of ." Tuesday"   endof
    3 of ." Wednesday" endof
    ." other day"
  endcase cr ;

2 day   → Tuesday
```

**`exit`**  
Exits the current word immediately.
```forth
: check-positive ( n -- )
  0 <= if ." not positive" cr exit then
  ." positive" cr ;
```

---

### 3.13 Exceptions

**`throw`** `( code -- )`  
Throws an exception with the given code. If the code is 0, does nothing.

**`catch`** `( xt -- code )`  
Executes the word xt. If it throws an exception, catches it and leaves the
code on the stack (0 if no exception occurred).

```forth
: may-fail
  42 throw ;

' may-fail catch
dup 0= if
  drop ." ok"
else
  ." error code: " .
then cr
\ prints: error code: 42
```

---

### 3.14 Deferred words

**`defer name`**  
Creates a word whose action can be changed at run time.

**`is name`** `( xt -- )`  
Assigns a new action to a deferred word.

```forth
defer display
' . is display
42 display   → 42

: display-nice ." Value: " . cr ;
' display-nice is display
42 display   → Value: 42
```

---

### 3.15 Basic input and output

**`emit`** `( code -- )`  
Prints the character with the given ASCII code.
```forth
65 emit   → A
```

**`key`** `( -- code )`  
Reads a character from the keyboard and pushes its ASCII code.

**`key?`** `( -- flag )`  
True if a character is available to read.

**`type`** `( addr len -- )`  
Prints a string of length len from addr, or prints a string from the stack.

**`accept`** `( addr max -- len )`  
Reads a line from the keyboard and stores it at addr. Returns the length read.

**`cr`**  
Prints a newline.

**`space`**  
Prints a space.

**`bl`** `( -- 32 )`  
Pushes the ASCII code for space (32).

**`page`**  
Clears the screen.

**`output-to`** `( object -- )`  
Redirects all pfforth output to the given Python object (must have a
`write()` method). Useful for dumping output to an open file or any
compatible stream.

**`output-to-console`**  
Restores Forth output to the normal console.

**`output-to-string`**  
Captures all Forth output into an internal buffer. Consumes no stack values.
The output is held until `output-get-string` is called.

**`output-get-string`** `( -- str )`  
Retrieves the text captured since `output-to-string` and automatically
restores output to the console. Leaves the string on the stack.

**`output-stream?`** `( -- object )`  
Pushes the currently active output stream object. Useful for saving
the current stream before redirecting and restoring it afterwards.

```forth
\ Capture output directly from Forth
output-to-string
42 . cr
." hello" cr
output-get-string   \ → "42 \nhello\n"
type
```

```python
# From Python: capture output in your own StringIO
import io
buf = io.StringIO()
f.push(buf)
f.execute('output-to')
f.execute('1 2 3 .s')
f.execute('output-to-console')
print(buf.getvalue())   # → <3> 1 2 3
```

**`input-from-string`** `( str -- )`  
Redirects Forth input (`key`, `key?`, `accept`) to read from the given string
instead of the keyboard. The REPL keeps reading from the keyboard;
only Forth input words are affected.

```forth
s" 42\n" input-from-string
accept    \ reads "42" from the string instead of the keyboard
```

**`input-from-console`**  
Restores Forth input to the original keyboard (stdin).

**`input-to`** `( object -- )`  
Redirects Forth input to any Python object with a `read()` method.
Allows using files, sockets or StringIO buffers as input source.

```python
# Redirect input from Python
import io
src = io.StringIO("hello world\n")
f.push(src)
f.execute('input-to')
f.execute('pad 80 accept')   # reads "hello world" from StringIO
f.execute('input-from-console')
```

**`input-stream?`** `( -- object )`  
Pushes the currently active input stream object.

---

### 3.16 Printing and formatting

**`.`** `( n -- )`  
Prints and consumes the top of stack.
```forth
42 .   → 42
```

**`.s`**  
Shows the stack contents without consuming them.
```forth
1 2 3 .s   → <3> 1 2 3
```

**`."  text"`**  
Prints the literal text that follows up to the next `"`.
```forth
." Hello world"   → Hello world
```

**`s"  text"`** `( -- string )`  
Pushes the text as a Python string on the stack. The closing delimiter is `"`.
Skips leading spaces between the word and the text.
```forth
s" pfforth" type   → pfforth
s" hello" s" world" type type   → worldhello
```

**`s'  text'`** `( -- string )`  
Identical to `s"` but uses single quote `'` as opening and closing delimiter.
Useful when the text contains double quotes.
```forth
s' file: "data.csv"' type   → file: "data.csv"
```

**`r|text|`** `( -- string )`  
Raw string: uses `|` as delimiter and **does not skip** leading spaces.
Equivalent to a raw string that preserves the content exactly as it
appears after `r|`, including leading spaces.
```forth
r|   exact indent| type   →    exact indent
r|path\folder\file| type
```

The three delimiters (`s"`, `s'`, `r|`) produce the same result on the
stack (a Python string) and can be used with any word that expects a
string, such as `type`, `load`, `evaluate`, `cd`, etc.

**`.r`** `( n width -- )`  
Prints n in a field of width characters (right-aligned).
```forth
42 6 .r   →     42
```

**`.dec`** `( n -- )`\ show the number of decimals you choose in stack.  
3.2340 2 .dec . --> 3.23 

**`char X`** `( -- code )`  
Pushes the ASCII code of the first character of the next token.
Can be used in interpretation mode and in compilation mode.
```forth
char A .   → 65
char ! .   → 33
```

**`[char] X`**  
Immediate version of `char` for use inside definitions.
Compiles the ASCII code as a literal in the word being defined.
```forth
: print-at   [char] @ emit ;
print-at   → @
```

The difference between the two is the same as between `5` and `[ 5 ]`:
`char` is evaluated at run time, `[char]` at compile time.

---

### 3.17 Strings and conversion

**`>str`** `( n -- string )`  
Converts the number on top to its string representation.

**`str>`** `( string -- n )`  
Converts a Python string to a number.

**`decimal`**  
Sets the numeric base to 10.

**`hex`**  
Sets the numeric base to 16. Numbers are printed and read in hexadecimal.
```forth
hex
FF .    → FF
decimal
255 .   → 255
```

**`binary`**  
Sets the numeric base to 2.

**`number`** `( string -- n )`  
Converts a string to a number in the current base.

**`>number`** `( string -- n remainder )`  
Converts the numeric part of a string, leaving the unconverted remainder.

**`evaluate`** `( string -- )`  
Executes the content of a string as Forth code.
```forth
s" 3 4 + ." evaluate   → 7
```

**`parse`** `( char -- addr len )`  
Reads input up to the delimiter character.

**`s>mem`** `( string -- addr len )`  
Copies a Python string to pfforth's memory space.

**`mem>s`** `( addr len -- string )`  
Reads bytes from memory space and returns them as a Python string.

s" hello" s>mem ---> put on stack add and len.

---

### 3.18 Files

All file words return a result code (`ior`):
0 means success, non-zero means error.

**`open-file`** `( addr len mode -- fd ior )`  
Opens a file. Modes: 0=read, 1=write, 2=read/write.

**`create-file`** `( addr len mode -- fd ior )`  
Creates or truncates a file and opens it.

**`close-file`** `( fd -- ior )`  
Closes the file.

**`delete-file`** `( addr len -- ior )`  
Deletes a file.

**`read-file`** `( addr len fd -- read ior )`  
Reads up to len bytes from the file into addr.

**`read-line`** `( addr max fd -- read end-of-file ior )`  
Reads one line from the file.

**`write-file`** `( addr len fd -- ior )`  
Writes len bytes from addr to the file.

**`write-line`** `( addr len fd -- ior )`  
Writes a line (appends a newline at the end).

**`file-size`** `( fd -- size ior )`  
Returns the file size in bytes.

**`file-position`** `( fd -- position ior )`  
Returns the current cursor position.

**`reposition-file`** `( position fd -- ior )`  
Moves the cursor to the given position.

**`flush-file`** `( fd -- ior )`  
Flushes the write buffer to disk.

**`rename-file`** `( addr1 len1 addr2 len2 -- ior )`  
Renames a file.

**`file-exists?`** `( addr len -- flag )`  
True if the file exists.

```forth
\ Example: write and read a file
s" test.txt" 1 create-file drop constant fd
s" Hello" 4 fd write-line drop
fd close-file drop

s" test.txt" 0 open-file drop constant fd2
pad 80 fd2 read-line drop drop
pad swap type cr       → Hello
fd2 close-file drop
```

---

### 3.19 Directory system

**`pwd`**  
Prints the current directory.

**`dir`**  
Lists files in the current directory.

**`cd`** `( addr len -- )`  
Changes to the given directory.
```forth
s" Documents" cd
pwd
```

---

### 3.20 Inspection and meta-words

**`words`**  
Lists all words in the dictionary.

**`see name`**  
Shows the definition of a word.
```forth
see square   → : square dup * ;
```

**`definitions`**  
Lists only user-defined words (not primitives).

**`help`**  
Shows a quick reference guide.

**`measure name`**  
Measures the execution time of a word and prints it.
```forth
measure factorial
```

**`:measure`** `( xt -- time_sec )`  
Measures the execution time of the xt on the stack and leaves the result.
Used inside a definition.

**`edit name`**  
Shows the definition of a word for editing (in the interactive REPL).
Changes the behavior of the word.

**`s" name" editor`**  
Opens a source file in the system editor. Searches for the name in:
- `extended-code/code/<name>.py` — CODE words
- `extended-code/forth/<name>.fth` — Forth scripts

If multiple files with that name are found, displays a list to choose from.

Behavior by platform:
- **a-Shell (iPad):** opens with the system `open` command.
- **macOS:** opens with TextEdit (or the default editor for `.py`/`.fth`).
- **Linux:** uses the `EDITOR` environment variable; falls back to `xdg-open`.
- **Windows:** `os.startfile`.
- **Replit / no graphical editor:** activates the built-in **line mini-editor**.

The mini-editor accepts these commands at the `edit>` prompt:

| Command | Action |
|---|---|
| `l` | Lists the file with line numbers |
| `number text` | Replaces line `number` with `text` |
| `e number` | Edits line `number` showing current content |
| `+text` | Appends `text` at end of file |
| `i number` | Inserts a line before `number` |
| `d number` | Deletes line `number` |
| `s` | Saves the file |
| `q` | Quits without saving |
| `sq` | Saves and quits |

```forth
s" actors" editor        \ opens extended-code/forth/actors.fth
s" httpget" editor       \ opens extended-code/code/wifi/httpget.py
```

**`forget name`**  
Removes a word from the dictionary along with all subsequently defined ones.

**`clear`**  
Empties the data stack completely.

**`cache-on`**  
Activates the inline caching system. This is the default mode when pfforth
starts. With caching active, each compiled word stores a direct reference
to its Python function, avoiding a dictionary lookup on every execution
and improving performance.

**`cache-off`**  
Deactivates inline caching. Compiled words look up the dictionary on every
execution. Useful when redefining words and needing existing definitions
to see the new version.

**`cache?`**  
Shows whether inline caching is active or not.

```forth
cache?       → Inline caching: active
cache-off
cache?       → Inline caching: inactive
cache-on
```

When to use `cache-off`: if you redefine a word with `:` and previously
compiled words keep calling the old version, disable the cache before
redefining. With cache active, already-compiled words point to the original
function and will not see the change.

---

### 3.21 Python interoperability

pfforth allows executing Python code directly from Forth, without leaving
the interpreter. There are three forms depending on the use case.

---

**`py" expression"`** `( -- result )`  
Evaluates a Python expression and pushes the result onto the Forth stack.
The closing delimiter is `"`. The result must be a value meaningful in Forth
(number, string, list, Python object, etc.).

Variables available inside the expression:
- `f` / `forth` — the pfforth interpreter itself
- `stack` — the Forth stack (Python list)
- `shared` — shared variable dictionary
- `push(v)` / `pop()` — helper functions

```forth
py" 2 ** 10" .        → 1024
py" len('hello')" .   → 5
py" [1, 2, 3]" .      → [1, 2, 3]
py" stack" .          \ shows current stack as Python list

\ Inside a definition
: power-10   py" 10 ** stack[-1]" swap drop ;
3 power-10 .   → 1000
```

---

**`py{ code }py`**  
Executes a block of Python code. Leaves nothing on the stack unless the
code explicitly calls `push()`. The block can span multiple lines.

Available variables: `f`, `forth`, `stack`, `shared`, `push`, `pop`, `execute`.

```forth
\ Single-line block
py{ print("hello from Python") }py

\ Multi-line block (in .fth file)
py{
  import math
  result = math.factorial(10)
  push(result)
}py
.   → 3628800

\ Interact with the stack
3 4 py{ a=pop(); b=pop(); push(a+b); push(a*b) }py
. .   → 12 7
```

---

**`py[ code ]py`**  
Version of `py{...}py` designed for use **inside Forth definitions**
(between `: ... ;`). It is compiled as part of the word and executes each
time the word is called.

```forth
: factorial-py { n -- result }
  py[
    import math
    push(math.factorial(pop()))
  ]py ;

10 factorial-py .   → 3628800
```

The difference between `py{...}py` and `py[...]py` is conceptual: both
execute Python, but `py[...]py` makes clear that the code is part of a
Forth definition and runs repeatedly with each call to the word.

---

**Python context common to all three modes**

| Variable/function | Description |
|------------------|-------------|
| `f` / `forth` | The complete pfforth interpreter |
| `stack` | The Forth stack (mutable Python list) |
| `shared` | Dictionary shared between Forth and Python |
| `push(v)` | Pushes v onto the Forth stack |
| `pop()` | Extracts and returns the top of stack |
| `execute(s)` | Executes a string as Forth code |

```forth
\ Example: call Forth from Python inside py{
py{
  execute("3 4 +")
  result = pop()
  push(result * 2)
}py
.   → 14

\ Access shared variables
42 s" key" py{ shared[pop()] = pop() }py
py" shared['key']" .   → 42
```

---

*End of Part 1*

---
---

# PART 2 — Vocabularies (IMPORT)

---

## Part 2 Index

### Chapter 4 — IMPORT System
4.1 How IMPORT works  
4.2 Vocabulary management words  

### Chapter 5 — WiFi Vocabulary (`code/wifi`)
5.1 Network utilities  
5.2 TCP and UDP sockets  
5.3 HTTP  
5.4 MQTT  
5.5 Opening URLs and browser  

### Chapter 6 — Math Vocabulary (`code/math`)
6.1 Vectors and matrices — literals  
6.2 Vector and matrix variables  
6.3 Vector operations  
6.4 Matrix operations  
6.5 Advanced linear algebra  
6.6 Scalar-vector and scalar-matrix operations  

### Chapter 7 — Camera Vocabulary (`code/camera`)
7.1 Opening and closing  
7.2 Frame capture  
7.3 Display  
7.4 Motion and person analysis  
7.5 Region of interest (ROI)  
7.6 Recorded video — navigation and saving  

### Chapter 8 — AI Vocabulary (`code/ai`)
8.1 Global state and explanation mode  
8.2 DATA module — data preparation  
8.3 PATTERN module — exploratory analysis  
8.4 MODEL module — training and evaluation  
8.5 VISION module — image analysis  
8.6 TEXT module — text processing  
8.7 AUDIO module — audio analysis  

### Chapter 9 — Auxiliary vocabularies
9.1 Strings (`code/strings`)  
9.2 Extended memory (`code/memory`)  
9.3 Double return stack (`code/stack`)  
9.4 Extended Python (`code/python`)  
9.5 System tools (`code/tools`)  
9.6 Utilities (`code/utils`)  
9.7 Christmas (`code/navidad`)  

---

## Chapter 4 — IMPORT System

### 4.1 How IMPORT works

The `IMPORT` command loads a Python vocabulary into the active pfforth
instance, adding new words to the dictionary. The vocabulary file is searched
in `extended-code/code/`.

```forth
IMPORT code/wifi
IMPORT code/camera
IMPORT code/ai
IMPORT code/math
```

Each vocabulary is a Python module that registers words when loaded.
Vocabularies can be loaded multiple times safely (idempotent).

**Search path:** `extended-code/code/<name>.py` or
`extended-code/code/<name>/__init__.py`.

### 4.2 Vocabulary management words

**`list-imports`** / **`imports`**  
Lists all available vocabularies and indicates which are loaded.

**`import-info nombre`**  
Shows a description of the given vocabulary and its words.

---

## Chapter 5 — WiFi Vocabulary

```forth
IMPORT code/wifi
```

Requires: `requests`, `paho-mqtt`.

### 5.1 Network utilities

**`resolve`** `( hostname -- ip )`  
Resolves a hostname to its IP address.
```forth
s" google.com" resolve type
```

**`my-ip`** `( -- ip )`  
Returns the local IP address of the machine.

**`wifi-config`** `( ssid password -- )`  
Saves WiFi credentials for later use with `wifi-connect`.

**`wifi-connect`** `( -- flag )`  
Attempts to connect with saved credentials. Leaves -1 on success, 0 on failure.

**`wifi-status`** `( -- )`  
Shows the status of the active WiFi connection.

### 5.2 TCP and UDP sockets

**`tcp-socket`** `( -- sock )`  
Creates a TCP socket and leaves it on the stack.

**`udp-socket`** `( -- sock )`  
Creates a UDP socket and leaves it on the stack.

**`connect`** `( sock addr port -- flag )`  
Connects the socket to the remote address. Leaves -1 on success.
```forth
tcp-socket s" example.com" 80 connect drop
```

**`bind`** `( sock port -- sock flag )`  
Binds the socket to a local port. The socket remains on the stack.

**`listen`** `( sock -- sock flag )`  
Puts the socket in listening mode (backlog=5).

**`sock-accept`** `( sock -- sock client-sock addr )`  
Accepts an incoming connection. Leaves the original socket, the new client
socket, and the address `"ip:port"` as a string.

**`send`** `( sock str -- n )`  
Sends `str` through the socket. Leaves the number of bytes sent.

**`recv`** `( sock n -- str )`  
Receives up to `n` bytes. Leaves data as a string.

**`sock-close`** `( sock -- )`  
Closes the socket.

TCP client example:
```forth
IMPORT code/wifi
tcp-socket s" httpbin.org" 80 connect drop
s" GET / HTTP/1.0\r\n\r\n" send drop
4096 recv type
```

### 5.3 HTTP

**`http-get`** `( url -- response )`  
Performs a GET request. Leaves the Python response object.

**`http-post`** `( url data -- response )`  
Performs a POST request. `data` can be a string or dictionary (sent as
JSON if dict).

**`http-status`** `( response -- code )`  
Extracts the HTTP status code (200, 404, etc.).

**`http-body`** `( response -- str )`  
Extracts the response body as a string.

**`http-json`** `( response -- dict )`  
Parses the response body as JSON and leaves a Python dictionary.

Complete example:
```forth
IMPORT code/wifi
s" https://httpbin.org/get" http-get
dup http-status .        → 200
http-body type
```

POST with JSON example:
```forth
py" {'name': 'pfforth', 'version': 2}" constant data
s" https://httpbin.org/post" data http-post
http-status .   → 200
```

### 5.4 MQTT

**`mqtt-connect`** `( broker port -- client )`  
Connects to the MQTT broker. Leaves the client object.
```forth
s" broker.hivemq.com" 1883 mqtt-connect constant my-mqtt
```

**`mqtt-subscribe`** `( client topic -- client )`  
Subscribes to the given topic. Returns the client for chaining.

**`mqtt-callback`** `( client word-name -- client )`  
Registers a Forth word as callback for received messages.
The word will receive the message on the stack each time one arrives.

**`mqtt-publish`** `( client topic msg -- client )`  
Publishes `msg` to `topic`. The client remains on the stack.
```forth
my-mqtt s" sensors/temp" s" 23.5" mqtt-publish drop
```

**`mqtt-loop`** `( client -- client )`  
Processes pending messages from the broker (network cycle).

**`mqtt-disconnect`** `( client -- )`  
Disconnects and frees the MQTT client.

Subscription with callback example:
```forth
: on-message ( msg -- )
  type cr ;

s" broker.hivemq.com" 1883 mqtt-connect
s" home/lights" mqtt-subscribe
s" on-message" mqtt-callback
constant my-mqtt

\ in the main loop:
my-mqtt mqtt-loop drop
```

### 5.5 Opening URLs and browser

**`browse`** `( url -- )`  
Opens the URL in the system browser. Works on macOS, Linux, Windows
and a-Shell/iOS (uses `open`). If the URL doesn't start with `http`,
`https://` is prepended.
```forth
s" google.com" browse
```

**`>web`** `( -- obj )`  
Creates an output stream that opens each line as a URL in the browser.
Used with `output-to`:
```forth
>web output-to
s" example.com" type cr   \ opens https://example.com
output-to-console
```

---

## Chapter 6 — Math Vocabulary

```forth
IMPORT code/math
```

Requires: `numpy`.

This vocabulary adds support for NumPy vectors and matrices directly
from the Forth stack.

### 6.1 Vectors and matrices — literals

**`[|`** / **`|]`**  
Delimiters for building lists (vectors or matrix rows).
```forth
[| 1 2 3 |]           \ Python list [1, 2, 3]
[| [| 1 2 |] [| 3 4 |] |]   \ 2×2 matrix
```

**`>vec`** `( v1 v2 ... vn n -- vec )`  
Builds a vector from `n` values on the stack.
```forth
1.0 2.0 3.0 3 >vec   \ [1.0, 2.0, 3.0]
```

**`>mat`** `( v1 ... cols rows -- mat )`  
Builds a matrix from values on the stack.
```forth
1 2 3 4 2 2 >mat   \ [[1,2],[3,4]]
```

### 6.2 Vector and matrix variables

**`vector: name`** `( -- )`  
Creates a named variable to store a vector.
```forth
vector: velocity
[| 1.0 2.0 3.0 |] s" velocity" v!
```

**`matrix: name`** `( -- )`  
Creates a named variable to store a matrix.

**`v!`** `( value name -- )`  
Saves a vector or value to the named variable.

**`v@`** `( name -- value )`  
Reads the value from the named variable.

**`mrand`** `( name rows cols -- )`  
Creates a random matrix (values 0-9) and saves it with the given name.
```forth
s" A" 3 3 mrand
```

**`mlist`** `( -- )`  
Lists all created vector and matrix variables.

### 6.3 Vector operations

**`v.`** `( name|vec -- )`  
Prints the vector formatted.

**`vlen`** `( name|vec -- n )`  
Length of the vector.

**`vi@`** `( name|vec idx -- val )`  
Reads the element at position `idx` (0-based).

**`v+`** `( vec1 vec2 -- vec3 )`  
Element-wise addition.

**`v-`** `( vec1 vec2 -- vec3 )`  
Element-wise subtraction.

**`vdot`** `( vec1 vec2 -- n )`  
Dot product.

**`vcross`** `( vec1 vec2 -- vec3 )`  
Cross product (3D vectors only).

### 6.4 Matrix operations

**`m.`** `( name|mat -- )`  
Prints the matrix formatted.

**`mlen`** `( name|mat -- rows cols )`  
Matrix dimensions.

**`mi@`** `( name|mat row col -- val )`  
Reads the element at `(row, col)` (0-based).

**`m+`** `( mat1 mat2 -- mat3 )`  
Element-wise addition.

**`m-`** `( mat1 mat2 -- mat3 )`  
Element-wise subtraction.

**`m*`** `( mat1 mat2 -- mat3 )`  
Matrix multiplication.

**`mtrans`** `( mat -- mat' )`  
Transpose.

**`minv`** `( mat -- mat' )`  
Inverse. Fails if the matrix is singular.

**`mdet`** `( mat -- n )`  
Determinant.

**`mid`** `( n -- mat )`  
Identity matrix of size n×n.

Example:
```forth
IMPORT code/math
[| [| 1 2 |] [| 3 4 |] |] constant A
[| [| 5 6 |] [| 7 8 |] |] constant B
A B m* m.
A mdet .   → -2.0
```

### 6.5 Advanced linear algebra

**`solve`** `( A b -- x )`  
Solves the linear system Ax = b. `b` is a vector.
```forth
[| [| 2 1 |] [| 1 3 |] |]
[| 5 10 |]
solve v.   \ solution of the system
```

**`eigen`** `( mat -- eigenvalues eigenvectors )`  
Eigenvalue decomposition.

**`svd`** `( mat -- U S Vt )`  
Singular value decomposition. Leaves three matrices U, S, Vt.

**`qr`** `( mat -- Q R )`  
QR decomposition.

**`lu`** `( mat -- L U )`  
LU decomposition.

### 6.6 Scalar-vector and scalar-matrix operations

**`vs+`** / **`vs-`** / **`vs*`** / **`vs/`** `( vec n -- vec' )`  
Adds, subtracts, multiplies or divides each vector element by the scalar.

**`ms+`** / **`ms-`** / **`ms*`** / **`ms/`** `( mat n -- mat' )`  
Same for matrices.

```forth
[| 1.0 2.0 3.0 |] 2 vs*   \ [2.0, 4.0, 6.0]
```

---

## Chapter 7 — Camera Vocabulary

```forth
IMPORT code/camera
```

Requires: `opencv-python`, `pillow`. Person detection (`cam-person?`)
uses YOLO if `onnxruntime` is available, and HOG as fallback.
On iPad/a-Shell without a graphical window, `cam-show` and `cam-preview`
automatically open an MJPEG server accessible from the browser.

### 7.1 Opening and closing

**`cam-open`** `( source -- )`  
Opens the video source. `source` can be:
- An integer (0, 1...) for a local camera.
- A string with an RTSP URL (`rtsp://ip/stream`).
- A string with an ESP32-CAM HTTP URL (`http://ip:81/stream`).
- A string with a path to an MP4, MOV or AVI file.

```forth
0 cam-open                             \ local camera
s" rtsp://192.168.1.10/stream" cam-open
s" video.mp4" cam-open
```

**`cam-close`** `( -- )`  
Closes the camera or video file and releases resources.

**`cam-open?`** `( -- flag )`  
Leaves -1 if a camera is open, 0 otherwise.

**`cam-info`** `( -- )`  
Shows resolution, FPS and source of the active camera.

### 7.2 Frame capture

**`cam-read`** `( -- flag )`  
Reads the next frame. Leaves -1 if a frame is available, 0 if the video
ended or there was an error. The frame is stored in `forth._ai['image']`
as a PIL Image object, available for AI vision words.

```forth
cam-read if
  img-info
then
```

### 7.3 Display

**`cam-show`** `( -- )`  
Shows the active frame with overlaid detections if any.
Does not block: returns control immediately.
- On Mac/Linux with a display: opens an OpenCV window.
- On iPad/a-Shell (headless): starts an MJPEG server and shows the URL.

**`cam-preview`** `( -- )`  
Shows the live stream until the user closes the window or presses 'q'.
Blocks until finished.
- On iPad starts the MJPEG server and blocks showing the URL.

**`cam-window-close`** `( -- )`  
Closes the OpenCV window if it was open.

### 7.4 Motion and person analysis

**`cam-bg-init`** `( -- )`  
Initializes the MOG2 background subtractor for motion analysis.
Useful in outdoor scenes with lighting variations.

**`cam-motion?`** `( min-area -- flag )`  
Detects motion in the active frame. `min-area` is the minimum blob size
in pixels to be considered real motion.
Leaves -1 if there is motion, 0 if not.
```forth
cam-bg-init
: watch
  begin
    cam-read drop
    500 cam-motion? if
      s" MOTION DETECTED" type cr
    then
  key? until ;
```

**`cam-person?`** `( -- flag )`  
Detects if there is at least one person in the active frame.
Uses YOLO with `onnxruntime` or HOG as fallback.
Leaves -1 if a person is found, 0 otherwise.
```forth
cam-read drop
cam-person? if s" Person detected" type cr then
```

### 7.5 Region of interest (ROI)

**`cam-zone!`** `( x1 y1 x2 y2 -- )`  
Defines a surveillance rectangle in pixels. `cam-motion?` will only
analyze this area, ignoring the rest of the image.
Useful for excluding trees, streets or other uninteresting areas.
```forth
100 50 400 300 cam-zone!
```

**`cam-zone-reset`** `( -- )`  
Removes the ROI zone and returns to analyzing the full image.

### 7.6 Recorded video — navigation and saving

**`cam-pos`** `( -- ms )`  
Current video position in milliseconds.

**`cam-seek`** `( ms -- )`  
Jumps to the given position in milliseconds.
```forth
30000 cam-seek   \ go to second 30
```

**`cam-save`** `( filename -- )`  
Saves the active frame (with overlaid detections if any)
to the given file. Supported formats: `.jpg`, `.png`, `.bmp`.
```forth
s" capture.jpg" cam-save
```

---

## Chapter 8 — AI Vocabulary

```forth
IMPORT code/ai
```

Requires: `pandas`, `scikit-learn` (base). For VISION: `pillow`,
`opencv-python`, `onnxruntime` (optional). For TEXT: `textblob`,
`sentence-transformers` (optional). For AUDIO: `librosa`, `soundfile`.

The AI vocabulary maintains a **global state** with the active dataset,
trained model, active image and active text. Most words operate on this
implicit state.

### 8.1 Global state and explanation mode

**`ai-status`** `( -- )`  
Shows the complete state: dataset, target, split, model,
last operation and explanation mode.

**`ai-reset`** `( -- )`  
Clears all AI state: data, model, images and last operation.

**`ai-verbose`** `( -- )`  
Activates narrative mode: after each AI operation, a brief explanation
of what was done and what the result means is printed.

**`ai-quiet`** `( -- )`  
Deactivates narrative mode (minimal output).

**`explain`** `( -- )`  
Narrates the last AI operation performed.

**`ai-why`** `( -- )`  
Explains why the results are what they are (cause and context).

**`ai-next`** `( -- )`  
Suggests the most appropriate next operation given the current state.

### 8.2 DATA module — data preparation

**`data-load`** `( filename -- )`  
Loads a CSV, Excel or other tabular format file as the active dataset.
```forth
s" iris.csv" data-load
```

**`data-info`** `( -- )`  
Shows shape, column types, null values and basic statistics.

**`data-head`** `( n -- )`  
Shows the first `n` rows (if `n=0` uses 5 by default).

**`data-shape`** `( -- rows cols )`  
Leaves the dataset dimensions on the stack.

**`data-cols`** `( -- col1 col2 ... n )`  
Lists columns and leaves them on the stack with their count.

**`data-types`** `( -- )`  
Lists columns with their type in plain language.

**`data-target`** `( colname -- )`  
Sets the target column for training and evaluation.
```forth
s" species" data-target
```

**`data-split`** `( ratio -- )`  
Splits the dataset into train/test. `ratio` is the test fraction
(e.g. `0.2` for 20% test).
```forth
0.2 data-split
```

**`data-norm`** `( -- )`  
Normalizes numeric columns to the range 0-1 (excluding the target column).

**`data-shuffle`** `( -- )`  
Randomizes the row order.

**`data-select`** `( col1 col2 ... n -- )`  
Keeps only the `n` given columns.
```forth
s" sepal_length" s" petal_length" s" species" 3 data-select
```

**`data-drop`** `( colname -- )`  
Removes the given column from the dataset.

**`data-fill`** `( value -- )`  
Fills null values with the given value.

**`data-save`** `( filename -- )`  
Saves the active dataset to disk.

### 8.3 PATTERN module — exploratory analysis

**`pat-corr`** `( -- )`  
Shows the correlation matrix and flags redundant columns.

**`pat-find`** `( -- )`  
Shows complete statistics for all columns.

**`pat-cluster`** `( n -- )`  
Groups the data into `n` clusters (k-means) and adds the `cluster` column.
```forth
3 pat-cluster
```

**`pat-pca`** `( n -- )`  
Applies PCA and adds PC1..PCn columns to the dataset.
```forth
2 pat-pca
```

**`pat-anomaly`** `( ratio -- )` / `( -- )`  
Detects anomalies with Isolation Forest. If `ratio` is given (0.0–0.5),
uses it as the expected anomaly fraction. Without argument, uses
automatic detection.
```forth
0.05 pat-anomaly
```

**`pat-sequence`** `( colname -- )`  
Analyzes a column as a time series: trend, autocorrelation,
sharp changes and terminal sparkline.

**`pat-graph`** `( threshold -- )`  
Links in a graph the columns whose absolute correlation exceeds
the given threshold.
```forth
0.8 pat-graph
```

### 8.4 MODEL module — training and evaluation

Choose the model type first, then train.

**`rf-model`** `( -- )`  
Prepares a Random Forest.

**`tree-model`** `( -- )`  
Prepares a decision tree.

**`svm-model`** `( -- )`  
Prepares SVM with RBF kernel.

**`knn-model`** `( -- )` / `( k -- )`  
Prepares KNN. If `k` is given, uses that number of neighbors (default 5).
```forth
5 knn-model
```

**`model-train`** `( -- )`  
Trains the active model with the training set.

**`model-eval`** `( -- score )`  
Evaluates on the test set and shows metrics. Leaves the score on the stack.

**`model-predict`** `( -- )`  
Shows a comparison table of actual vs predicted for the test set.

**`model-matrix`** `( -- )`  
Confusion matrix (classification) or error histogram (regression).

**`model-importance`** `( -- )`  
Feature importance. Native for RF and trees; by permutation for KNN and SVM.

**`model-cv`** `( -- )` / `( n -- )`  
Cross-validation with `n` folds (default 5).

**`model-save`** `( name -- )`  
Saves the model to `models/<name>.pkl`.

**`model-load`** `( name -- )`  
Loads the model from `models/<name>.pkl`.

Complete typical workflow:
```forth
IMPORT code/ai
s" titanic.csv" data-load
s" survived" data-target
0.2 data-split
rf-model
model-train
model-eval .     \ prints score and leaves it on the stack
model-matrix
s" titanic-rf" model-save
```

### 8.5 VISION module — image analysis

Vision words operate on the **active image**, which is loaded
with `img-load` or captured with `cam-read`.

**`img-load`** `( filename -- )`  
Loads an image from a file as the active image.
```forth
s" photo.jpg" img-load
```

**`img-info`** `( -- )`  
Shows resolution, color mode and metadata of the active image.

**`img-size`** `( -- w h )`  
Width and height in pixels.

**`img-resize`** `( w h -- )`  
Resizes the active image to w×h pixels.

**`img-crop`** `( x y w h -- )`  
Crops from corner `(x, y)` with size w×h pixels.

**`img-gray`** `( -- )`  
Converts the active image to grayscale.

**`img-save`** `( filename -- )`  
Saves the active image to disk.

**`img-detect`** `( -- n )`  
Detects objects in the active image. Uses YOLO with onnxruntime or
HOG/Haar as fallback. Leaves the number of detected objects.

**`detect-show`** `( -- )`  
Shows a table with the detections from the last `img-detect`.

**`detect-count`** `( label -- n )`  
Counts how many objects of type `label` were detected.

**`detect-boxes`** `( -- list )`  
Leaves the detection list on the stack as dicts `{label, conf, box}`.

**`img-draw-boxes`** `( filename -- )`  
Saves a copy of the image with drawn boxes and labels.

**`img-classify`** `( -- label confidence )`  
Classifies the active image (MobileNetV2 or color/brightness analysis
as fallback). Shows top-3 on screen.

**`img-embed`** `( -- vec )`  
Generates an embedding vector of the active image (CLIP visual or
RGB histogram as fallback).

**`img-ref!`** `( -- )`  
Saves the active image as the reference image.

**`img-sim`** `( -- score )`  
Calculates the similarity between the active image and the reference (0.0–1.0).

**`img-anomaly`** `( threshold -- flag )`  
Compares the active image with the reference. Leaves -1 if the difference
exceeds the threshold (anomaly detected), 0 otherwise.

**`clip-match`** `( label1 label2 ... n -- label confidence )`  
Chooses the label that best describes the active image from the `n`
given candidates. Uses CLIP or histogram+keyword similarity.
```forth
s" cat" s" dog" s" person" 3 clip-match type
```

**`face-detect`** `( -- n )`  
Detects faces in the active image with Haar classifier. Leaves the count.

**`face-count`** `( -- n )`  
Counts faces without showing details.

**`face-neighbors!`** `( n -- )`  
Adjusts the `minNeighbors` parameter of the Haar detector (typical range: 5–15).
Higher values reduce false positives.

### 8.6 TEXT module — text processing

**`txt-load`** `( filename -- )`  
Loads a text file as the active text.

**`txt-set`** `( str -- )`  
Sets the active text from a string on the stack.
```forth
s" The sky is blue." txt-set
```

**`txt-save`** `( filename -- )`  
Saves the active text to disk.

**`txt-info`** `( -- )`  
Shows word, sentence, paragraph and character counts of the active text.

**`txt-words`** `( -- n )`  
Leaves the word count on the stack.

**`txt-clean`** `( -- )`  
Cleans the active text: lowercase, no extra punctuation, normalized spaces.

**`txt-lang`** `( -- lang )`  
Detects the language of the active text (`"es"`, `"en"`, `"fr"`, etc.).
Requires `langdetect`.

**`txt-sentiment`** `( -- label score )`  
Analyzes the sentiment of the active text. Leaves the label (`"positive"`,
`"negative"`, `"neutral"`) and the score as a float.
Requires `textblob`.

**`txt-keywords`** `( n -- )`  
Shows the top `n` keywords from the active text.

**`txt-summary`** `( n -- )`  
Shows a summary of the active text in `n` sentences.

**`txt-tokens`** `( text -- tokens n )`  
Splits the text into tokens and leaves the list and count on the stack.

**`txt-embed`** `( text -- vec )`  
Generates a sentence embedding with `sentence-transformers`.

**`txt-sim`** `( text1 text2 -- similarity )`  
Cosine similarity between two texts (0.0–1.0).

**`txt-generate`** `( prompt maxlen -- text )`  
Generates text with local GPT-2 from the prompt.
Requires `transformers`.

### 8.7 AUDIO module — audio analysis

**`aud-load`** `( filename -- )`  
Loads an audio file as the active audio (WAV, MP3, FLAC, etc.).
```forth
s" recording.wav" aud-load
```

**`aud-save`** `( filename -- )`  
Saves the active audio to disk (`.wav` recommended).

**`aud-info`** `( -- )`  
Shows duration, sample rate, number of samples and maximum amplitude.

**`aud-duration`** `( -- seconds )`  
Duration of the active audio in seconds (float).

**`aud-waveform`** `( -- )`  
Draws the audio waveform in the terminal using block characters.

**`aud-spectro`** `( -- )`  
Shows the magnitude spectrogram in the terminal.

**`aud-features`** `( -- vec )`  
Extracts 13 MFCCs (temporal mean) and leaves them as a list on the stack.
Useful as features for classification.

**`aud-pitch`** `( -- hz )`  
Fundamental frequency in Hz (float).

**`aud-tempo`** `( -- bpm )`  
Estimated tempo in BPM (float).

**`aud-trim`** `( -- )`  
Removes silence at the beginning and end of the active audio (in-place).

**`aud-classify`** `( -- label confidence )`  
Classifies the type of active audio (music, voice, silence, noise, etc.)
using MFCCs and a trained classifier.

**`aud-transcribe`** `( -- text )`  
Transcribes the active audio to text. Uses Whisper if available,
or SpeechRecognition as alternative.
Leaves the transcribed string on the stack.

---

## Chapter 9 — Auxiliary vocabularies

### 9.1 Strings (`code/strings`)

```forth
IMPORT code/strings
```

**`compare`** `( str1 str2 -- n )`  
Compares two strings: -1 if str1 < str2, 0 if equal, 1 if str1 > str2.

**`search`** `( str1 str2 -- str3 u3 flag )`  
Searches for `str2` inside `str1`. If found, leaves the substring
from that position, its length and -1. If not found, leaves the original
string, its length and 0.

**`/string`** `( str n -- str2 u2 )` / `( addr u n -- addr+n u-n )`  
Advances `n` characters from the start of the string.

**`-trailing`** `( str -- str2 u2 )` / `( addr u1 -- addr u2 )`  
Removes trailing spaces from the string. Leaves the result and its length.

**`blank`** `( addr u -- )`  
Fills `u` bytes of memory starting at `addr` with spaces (ASCII 32).

### 9.2 Extended memory (`code/memory`)

```forth
IMPORT code/memory
```

**`align`** `( -- )`  
Aligns the `HERE` pointer to the next cell boundary.

**`aligned`** `( addr -- addr' )`  
Returns the next cell-aligned address from `addr`.

**`chars`** `( n -- n' )`  
Converts `n` characters to address units (in pfforth, 1:1).

**`char+`** `( addr -- addr+1 )`  
Advances a character address by one.

**`2@`** `( addr -- x1 x2 )`  
Reads two consecutive cells from `addr`.

**`2!`** `( x1 x2 addr -- )`  
Writes two consecutive cells to `addr`.

### 9.3 Double return stack (`code/stack`)

```forth
IMPORT code/stack
```

**`2>r`** `( x1 x2 -- )` `( R: -- x1 x2 )`  
Moves two values from the data stack to the return stack.

**`2r>`** `( -- x1 x2 )` `( R: x1 x2 -- )`  
Moves two values from the return stack to the data stack.

**`2r@`** `( -- x1 x2 )` `( R: x1 x2 -- x1 x2 )`  
Copies (without consuming) two values from the return stack.

These three words are the double version of `>r`, `r>` and `r@`.
Useful for preserving two values during a loop body:
```forth
IMPORT code/stack
: sum-squares { a b -- n }
  a b 2>r
  r@ r@ * 2r> * +
;
```

### 9.4 Extended Python (`code/python`)

```forth
IMPORT code/python
```

**`py-run`** `( filename -- )`  
Executes a `.py` file with full access to the Forth interpreter.
If the name does not end in `.py`, it is appended automatically.
Searches the file in the current directory and in `extended-code/`.
```forth
s" analysis.py" py-run
```

**`py-var!`** `( value name -- )`  
Saves a value to the shared variable `forth.shared[name]`.
```forth
42 s" result" py-var!
```

**`py-var@`** `( name -- value )`  
Reads the value from the shared variable `forth.shared[name]`.
```forth
s" result" py-var@   .   → 42
```

These words complement `py"`, `py{` and `py[` for data exchange
between Forth and Python in a more explicit way.

### 9.5 System tools (`code/tools`)

```forth
IMPORT code/tools
```

**`hola`** `( -- )`  
Prints a pfforth welcome message. Useful for verifying the interpreter
is active.

**`ms`** `( n -- )`  
Pauses execution for `n` milliseconds.
```forth
500 ms   \ wait half a second
```

### 9.6 Utilities (`code/utils`)

```forth
IMPORT code/utils
```

**`dict@`** `( dict key -- val )`  
Accesses the value of key `key` in the Python dictionary `dict`.
Returns `'?'` if the key does not exist.
```forth
py" {'a': 1, 'b': 2}" s" a" dict@   .   → 1
```

Useful for working with HTTP JSON responses or Python data that
arrives on the stack as dictionaries.

### 9.7 Christmas (`code/navidad`)

```forth
IMPORT code/navidad
```

**`arbre`** `( -- )`  
Draws a colored Christmas tree in the terminal and shows a festive
message. An Easter egg included in pfforth.
```forth
arbre
```

---

*End of Part 2*

---

# PART 3 — Scripts, demos and advanced programming

---

## Part 3 Index

### Chapter 10 — Persistence
### Chapter 11 — The actor model
### Chapter 12 — Example Forth scripts
### Chapter 13 — Network demos

---

## Chapter 10 — Persistence

pfforth can save and load word definitions in `.fth` files,
allowing code reuse across sessions.

**`s" name" save`**  
Saves all user-defined words to `name.fth`.
The file is created in the current working directory. The format is
standard Forth code, human-readable and editable by hand.
```forth
: square dup * ;
: cube dup square * ;
s" my-words" save   \ saves to my-words.fth
```

**`s" name" load`**  
Loads and executes a `.fth` file. Searches the current directory and
also `extended-code/forth/`. The extension does not need to be written.
```forth
s" my-words" load
s" actors" load          \ loads extended-code/forth/actors.fth
```

**`lsforth`**  
Lists all `.fth` files available in the current directory
and in `extended-code/forth/`, indicating which ones are already loaded.

**`s" name" rmsave`**  
Deletes a saved `.fth` file.

**`s" name" editor`**  
Opens a source file in the system editor. Searches for the name in:
- `extended-code/code/<name>.py` — CODE words
- `extended-code/forth/<name>.fth` — Forth scripts

If multiple files with that name are found, displays a list to choose from.

Behavior by platform:
- **a-Shell (iPad):** opens with the system `open` command.
- **macOS:** opens with TextEdit (or the default editor for `.py`/`.fth`).
- **Linux:** uses the `EDITOR` environment variable; falls back to `xdg-open`.
- **Windows:** `os.startfile`.
- **Replit / no graphical editor:** activates the built-in **line mini-editor**.

The mini-editor accepts these commands at the `edit>` prompt:

| Command | Action |
|---|---|
| `l` | Lists the file with line numbers |
| `number text` | Replaces line `number` with `text` |
| `e number` | Edits line `number` showing current content |
| `+text` | Appends `text` at end of file |
| `i number` | Inserts a line before `number` |
| `d number` | Deletes line `number` |
| `s` | Saves the file |
| `q` | Quits without saving |
| `sq` | Saves and quits |

```forth
s" actors" editor        \ opens extended-code/forth/actors.fth
s" httpget" editor       \ opens extended-code/code/wifi/httpget.py
```

The files in `extended-code/forth/` are the library scripts
included with pfforth. They can be loaded by name without a path:
```forth
s" actors"           load   \ actor model (Phase 1+2+3)
s" actor-log"        load   \ centralized logger
s" actor-watchdog"   load   \ automatic supervision
s" actor-transport"  load   \ distributed transport (Phase 3)
s" actor-camara"     load   \ camera actor with detection
s" demo-video"       load   \ recorded video analysis
s" actor-system-demo" load  \ multi-actor system demo
s" actor-distributed-demo" load  \ distributed demo
s" iss"              load   \ ISS tracker
s" cirbuf"           load   \ circular buffer
s" vision"           load   \ alias for IMPORT code/ai/vision
s" text"             load   \ alias for IMPORT code/ai/text
s" audio"            load   \ alias for IMPORT code/ai/audio
```

---

## Chapter 11 — The actor model

pfforth includes a complete actor model for concurrent and distributed
programming. Each actor is an independent Forth instance with its own
stack and message queue, running in an operating system thread.

The REPL is always **actor 0** and never blocks. Actors are created
with `actor-spawn`, started with `actor-run`, and communicate
exclusively through messages.

### 11.1 Concepts: actors, messages, queues

- **Actor**: Forth instance with its own thread and message queue. Inherits
  all words and variables from the parent interpreter at the time of creation.
- **Message**: any Forth value (number, string, list, Python object).
  Sent with `actor-send` and received with `receive`.
- **Queue**: each actor has an internal FIFO queue. `actor-send` is
  non-blocking; `receive` blocks until a message arrives.
- **Reactive mode** (default): the actor waits for messages and reacts.
- **Proactive mode**: the actor receives automatic periodic ticks.

### 11.2 Phase 1 — Essential primitives

```forth
s" actors" load   \ loads helpers and documents all words
```

**`actor-spawn`** `( xt|name -- actor-id )`  
Creates a new actor from a Forth word. Accepts:
- An execution token: `' my-word actor-spawn`
- A string: `s" my-word" actor-spawn`

The actor remains in *pending* state until `actor-run` is called.
```forth
s" counter-body" actor-spawn value cnt
```

**`actor-run`** `( -- )`  
Starts all pending actors. Called once after creating all the actors
to be started together.

**`actor-kill`** `( actor-id -- )`  
Stops and removes the actor. Sends an internal end signal; the actor
terminates cleanly upon receiving it.

**`actor-send`** `( value actor-id -- )`  
Sends a message to an actor. Does not block. In Phase 3, automatically
routes to remote actors if a route is registered.
```forth
42 cnt actor-send
```

**`receive`** `( -- msg )`  
Blocks the current actor until a message arrives. Also works
from the REPL (actor 0) to receive replies.

**`receive-timeout`** `( ms -- value found )`  
Like `receive`, but with a time limit. If nothing arrives within `ms`
milliseconds, leaves `0 0` on the stack. If something arrives, leaves `value -1`.
```forth
500 receive-timeout
if  ." received: " . cr
else drop ." timeout" cr
then
```

**`actor-id`** `( -- id )`  
Returns the id of the current actor (0 in the REPL).

**`actor-alive?`** `( actor-id -- flag )`  
-1 if the actor is alive, 0 if not.

**`actor-list`** `( -- )`  
Shows a table with all registered actors and their status.

**`reactive`** `( actor-id -- )`  
Sets the actor to reactive mode (default). The actor waits for messages
with `receive`.

**`proactive`** `( interval-ms actor-id -- )`  
Sets the actor to proactive mode. The actor receives an automatic tick
every `interval-ms` milliseconds via `receive`.
```forth
s" ticker-body" actor-spawn value tmr
500 tmr proactive
actor-run
```

**`ms`** `( n -- n )`  
Transparent: `n` is already in milliseconds. For readability.

**`s`** `( n -- n*1000 )`  
Converts seconds to milliseconds.
```forth
5 s   \ → 5000
```

Complete example — reactive counter actor:
```forth
s" actors" load

: counter-body ( -- )
  0
  begin
    receive
    dup -1 = if drop drop exit then
    + dup . cr
  again ;

s" counter-body" actor-spawn value cnt
actor-run

42 cnt actor-send
10 cnt actor-send
-1 cnt actor-send   \ stops the actor
```

### 11.3 Phase 2 — Advanced messaging and supervision

**`sender-id`** `( -- id )`  
Inside an actor, returns the id of the actor that sent the last
received message. Useful for replying to the sender.

**`reply`** `( value -- )`  
Sends `value` to the actor that sent the last message (equivalent to
`value sender-id actor-send` but more convenient).

**`broadcast`** `( value -- )`  
Sends `value` to all living actors except the current one.

**`actor-wait`** `( actor-id -- )`  
Blocks the caller (the REPL or another actor) until the given actor
terminates.
```forth
cnt actor-wait   \ wait for cnt to finish
```

Echo actor with reply example:
```forth
: echo-body ( -- )
  begin
    receive
    dup 0 = if drop exit then
    dup ." echo: " . cr
    2 * reply        \ replies double to the sender
  again ;

s" echo-body" actor-spawn value echo
actor-run

42 echo actor-send
receive .   \ → 84
0 echo actor-send
```

### 11.4 Phase 3 — Distributed actors

Phase 3 allows `actor-send` to route messages **transparently** to actors
running on other machines (RPi, ESP32, another Mac/iPad), using WiFi
(MQTT or TCP) or UART/SPI.

The actor code **does not change** — only the route configuration at startup
varies for each node.

```forth
s" actors" load
s" actor-transport" load
```

**Routing table**

**`wifi-ruta-add`** `( actor-id host port topic -- )`  
Registers a WiFi MQTT route for the remote `actor-id`. Automatically starts
the OUT transport actor and registers it.
```forth
10 s" 192.168.1.10" 1883 s" pfforth/rpi/in" wifi-ruta-add
```

**`uart-ruta-add`** `( actor-id device baud -- )`  
Registers a UART route for the remote `actor-id`.
```forth
20 s" /dev/tty.usbmodem1" 115200 uart-ruta-add
```

**`registrar-ruta`** `( actor-id transport-str transport-actor-id -- )`  
Low-level primitive: manually registers a route using an already-started
transport actor.

**`ruta-buscar`** `( actor-id -- endpoint-str | 0 )`  
Returns the remote endpoint for the actor, or 0 if local.

**`ruta-del`** `( actor-id -- )`  
Removes the route (the actor becomes local again).

**`rutas`** `( -- )`  
Shows the complete routing table.

**Outgoing (OUT) transport actors**

| Word | Stack | Description |
|---|---|---|
| `actor-wifi-out` | `( host port topic -- id )` | Publishes JSON over MQTT |
| `actor-wifi-tcp-out` | `( host port -- id )` | Sends JSON over TCP |
| `actor-uart-out` | `( device baud -- id )` | Binary frames over UART |
| `actor-spi-out` | `( device speed -- id )` | Binary frames over SPI |

**Incoming (IN) transport actors**

| Word | Stack | Description |
|---|---|---|
| `actor-wifi-in` | `( host port topic -- id )` | MQTT subscriber |
| `actor-wifi-tcp-in` | `( port -- id )` | TCP server |
| `actor-uart-in` | `( device baud -- id )` | UART reader |
| `actor-spi-in` | `( device speed -- id )` | SPI reader |

**WiFi protocol (MQTT):** JSON envelope  
`{"proto":"pfforth-actor","v":1,"to":<id>,"from":<id>,"msg":<value>}`

**UART protocol:** binary frame  
`[0xAC][0xE0][len_hi][len_lo][json…]`

Example — Mac node connected to RPi by MQTT and to ESP32 by UART:
```forth
s" actors" load
s" actor-transport" load

\ Listen for incoming messages from the Mac
s" broker.local" 1883 s" pfforth/mac/in" actor-wifi-in drop

\ Route to sensor (actor 10) on the RPi
10 s" 192.168.1.10" 1883 s" pfforth/rpi/in" wifi-ruta-add

\ Route to display (actor 20) on the ESP32
20 s" /dev/tty.usbmodem1" 115200 uart-ruta-add

rutas   \ shows active configuration

\ From here, actor-send routes automatically:
s" hello" 10 actor-send   \ goes via MQTT to the RPi
99 20 actor-send          \ goes via UART to the ESP32
```

### 11.5 High-level Forth helpers

Defined in `actors.fth`:

**`spawn-run`** `( xt|name -- actor-id )`  
Creates and starts an actor in a single line.
```forth
s" counter-body" spawn-run value cnt
\ equivalent to:
\ s" counter-body" actor-spawn value cnt
\ actor-run
```

**`send-to`** `( value actor-id -- )`  
Alias of `actor-send` with a more natural reading order.
```forth
42 send-to cnt
```

**`alive?`** `( actor-id -- flag )`  
Alias of `actor-alive?`.

### 11.6 Centralized logger

```forth
s" actor-log" load
```

**`actor-log-start`** `( -- log-id )`  
Starts the centralized logger actor (idempotent: if it already exists,
returns the existing id). All log words send messages to it;
the logger serializes the output.

**`log-info`** `( str -- )`  
Sends an INFO level message to the logger.

**`log-warn`** `( str -- )`  
Sends a WARN level message.

**`log-error`** `( str -- )`  
Sends an ERROR level message.

**`log`** `( str -- )`  
Alias of `log-info` for quick use (defined in `actor-log.fth`).

Output format:
```
HH:MM:SS.mmm [INFO ] [actor-1] message
HH:MM:SS.mmm [WARN ] [actor-2] warning
HH:MM:SS.mmm [ERROR] [actor-3] critical failure
```

Example:
```forth
s" actors" load
s" actor-log" load
actor-log-start drop

: worker
  s" worker started" log-info
  0 begin
    receive
    dup -1 = if drop s" worker finished" log-info exit then
    1 + dup . cr
  again ;

s" worker" spawn-run value wrk
10 wrk actor-send
-1 wrk actor-send
wrk actor-wait
```

### 11.7 Watchdog — automatic supervision

```forth
s" actor-watchdog" load
```

**`actor-watchdog`** `( interval-ms max-retries actor-id -- watchdog-id )`  
Supervises `actor-id` and automatically restarts it if it terminates
unexpectedly. Checks every `interval-ms` ms. `max-retries=-1`
means unlimited restarts. The watchdog is stopped with
`actor-kill watchdog-id`.
```forth
s" fragile-worker" spawn-run value wrk
500 -1 wrk actor-watchdog value wdg   \ supervise forever
\ ... when you want to stop:
wdg actor-kill
```

Helpers defined in `actor-watchdog.fth`:

**`watch-forever`** `( interval-ms actor-id -- watchdog-id )`  
Supervises with unlimited restarts.

**`watch-limited`** `( interval-ms max actor-id -- watchdog-id )`  
Direct alias of `actor-watchdog`.

**`watchdog-stop`** `( watchdog-id -- )`  
Alias of `actor-kill` for stopping the watchdog.

### 11.8 NTP and synchronized time

**`actor-ntp`** `( interval-ms -- actor-id )`  
Starts a proactive actor that synchronizes the clock with `pool.ntp.org`
using raw UDP (no external dependencies). With `interval-ms=0`
it syncs once and terminates. The offset is stored for
`actor-time` to use.
```forth
300000 actor-ntp drop   \ sync every 5 minutes
```

**`actor-time`** `( -- ms )`  
Returns the current time in Unix-ms adjusted by the NTP offset.
Useful for correlating log timestamps across different nodes.
```forth
actor-time . cr   \ synchronized time in ms
```

---

## Chapter 12 — Example Forth scripts

### 12.1 actors.fth

Reference module for the actor model. Load with:
```forth
s" actors" load
```

Contains:
- Documentation for all actor primitives (Phases 1, 2, 3).
- Helpers: `spawn-run`, `send-to`, `alive?`.
- **Example 1** — `counter-body`: counter actor. Receives numbers,
  accumulates the sum and prints it. Terminates with -1.
- **Example 2** — `echo-body`: echo actor with `reply`. Receives a value,
  prints it and replies double to the sender.
- **Example 3** — `ticker-body`: proactive actor. Receives a tick every
  N ms and increments an internal counter.

### 12.2 actor-camara.fth

Camera actor with person detection. Load with:
```forth
IMPORT code/camera
s" actor-camara" load
```

**Main words:**

**`camara-start`** `( -- )`  
Starts the actor with local camera 0.

**`camara-start-url`** `( url -- )`  
Starts the actor with a URL (IP camera, ESP32-CAM or MP4 file).
```forth
s" http://192.168.1.100:81/stream" camara-start-url
```

**`camara-stop`** `( -- )`  
Stops the camera actor cleanly.

**`camara-exterior`** `( -- )`  
Activates outdoor mode: uses MOG2 filter to ignore background variations
(wind, lights, trees). Detection is two-stage:
first `cam-motion?` (cheap) and only if there is motion `cam-person?`
(YOLO).

**`camara-interior`** `( -- )`  
Indoor mode (default): without MOG2, detects persons directly.

**`camara-alarma!`** `( actor-id -- )`  
Registers an alarm actor that will receive the timestamp (ms) each time
a person is detected.
```forth
s" my-alarm" spawn-run value alarm
alarm camara-alarma!
camara-start
```

**`camara-area!`** `( px2 -- )`  
Adjusts the minimum blob area for `cam-motion?` in outdoor mode.
```forth
800 camara-area!
```

Example with ROI zone in outdoor mode:
```forth
IMPORT code/camera
s" actor-camara" load

camara-exterior
800 camara-area!
camara-start
100 50 620 430 cam-zone!   \ ignore edges with trees
\ ... some time later:
camara-stop
```

### 12.3 demo-video.fth

Recorded video analysis. Load with:
```forth
IMPORT code/camera
s" demo-video" load
```

**`ver-video`** `( filename -- )`  
Plays the video in a window. On iPad/headless opens the MJPEG server.
```forth
s" video.mp4" ver-video
```

**`ver-video-personas`** `( filename -- )`  
Plays the video with person detection on screen. Prints the
timestamp when a person is detected.

**`analizar-video`** `( filename -- )`  
Processes the entire video silently (no window). When done shows
the maximum number of persons simultaneously detected by object type.
Ideal for Replit/iPad/headless server.
```forth
s" recording.mp4" analizar-video
```

Navigate to a specific point before playing:
```forth
s" video.mp4" cam-open
cam-open? if
  90000 cam-seek      \ jump to second 90 (1:30)
  cam-preview
  cam-close
then
```

### 12.4 actor-system-demo.fth

Demo of a multi-actor system with logger, worker, monitor and watchdog.
Load with:
```forth
s" actor-system-demo" load
```

The system starts automatically when the file is loaded and shows:
- Active centralized logger.
- Reactive worker that accumulates sums and replies with `reply`.
- Proactive monitor that sends values periodically to the worker
  and displays the replies.
- Watchdog that restarts the worker if it simulates a crash (value -99).

This is the recommended starting point for understanding how to combine
Phases 1 and 2 in a real system.

### 12.5 actor-distributed-demo.fth

Distributed multi-microcontroller system demo. Load with:
```forth
s" actor-distributed-demo" load
```

Production scenario:
```
Mac/iPad (REPL) ──WiFi MQTT──► Raspberry Pi (sensor)
      │
    UART
      │
    ESP32 (display)
```

**`demo-local`** `( -- )`  
Runs the complete demo without hardware: sensor, display and coordinator
in the same process, communicating via local queues. The actor code is
identical to what would run in production.
```forth
demo-local
```

**`demo-rutas`** `( -- )`  
Shows how routes would be configured on the Mac node in production
(without starting real transports).

The file also includes the words `arranque-mac`,
`arranque-rpi` and `arranque-esp32` (commented out) to enable
the system with real hardware by uncommenting them.

### 12.6 iss.fth

International Space Station tracker. Load with:
```forth
IMPORT code/wifi
s" iss" load
```

**`iss-pos`** `( -- lat lon )`  
Queries the public API and leaves latitude and longitude on the stack.

**`iss.`** `( -- )`  
Shows the complete position with timestamp.
```forth
iss.
\ → Timestamp : 1714000000
\ → Latitude  : 23.4
\ → Longitude : -45.2
```

### 12.7 cirbuf.fth

Circular buffer of configurable size. Load with:
```forth
s" cirbuf" load
```

Variables: `buf-size` (size, default 8), `head`, `tail`, `count`.

**`w!`** `( n -- )`  
Writes a value to the buffer (if not full).

**`w@`** `( -- n )`  
Reads a value from the buffer (if not empty).

**`buf-full?`** `( -- flag )`  
-1 if the buffer is full.

**`buf-empty?`** `( -- flag )`  
-1 if the buffer is empty.

**`w?`** `( -- )`  
Shows current head, tail and count.

**`reset-w`** `( -- )`  
Resets the buffer to zero.

Example:
```forth
s" cirbuf" load
16 buf-size !   \ increase size
1 w!  2 w!  3 w!
w@  .   → 1
w@  .   → 2
w?          \ shows state
```

### 12.8 vision, text and audio modules

These files are aliases that load the corresponding AI vocabulary:

```forth
s" vision" load   \ ≡ IMPORT code/ai/vision
s" text"   load   \ ≡ IMPORT code/ai/text
s" audio"  load   \ ≡ IMPORT code/ai/audio
```

All words are documented in Chapter 8 of Part 2.

---

## Chapter 13 — Network demos

### 13.1 wifi-stream.fth

Camera or video streaming to any browser on the local network
(or from the internet with port-forwarding). The REPL stays free while
the stream is active.

```forth
IMPORT code/camera
s" wifi-stream" load
```

**`cam-stream-start`** `( -- )`  
Starts streaming from the active camera (must be open with
`cam-open`). Opens an MJPEG server on the configured port.
```forth
0 cam-open
cam-stream-start
\ → + Camera streaming active  (REPL free)
\ → Local network:  http://192.168.1.42:8765
```

**`cam-stream-stop`** `( -- )`  
Stops camera streaming.

**`video-stream-start`** `( src -- )`  
Starts streaming a video file. `src` is the path to the file.
Searches in the current directory, `~/Documents/` and `~/`.
```forth
s" movie.mp4" video-stream-start
\ → Local network:  http://192.168.1.42:8765
```

**`video-stream-stop`** `( -- )`  
Stops video streaming.

**`wifi-stream-port`**  
Variable that controls the server port (default 8765).
```forth
9000 wifi-stream-port !
```

To access from the internet: configure port-forwarding on your router
for port 8765 (or your chosen port) to the machine's local IP.
Share your public IP with whoever wants to watch the stream.

For ESP32 or other micros without an OS: run `wifi-connect` before
starting the stream.

### 13.2 wifi-send.fth

TCP transfer of files and text between two pfforth instances.
Actors run in the background; the REPL does not block.

```forth
s" wifi-send" load
```

**`wifi-send-start`** `( -- )`  
Starts the TCP sender actor. Waits for send messages.

**`wifi-send`** `( ip src -- )`  
Sends `src` to the given IP. Automatically detects whether `src` is:
- An existing file path → sends the file.
- A text string → sends as text.
- A number → sends as text.

```forth
wifi-send-start
s" 192.168.1.50" s" photo.jpg" wifi-send
\ → + Sending: photo.jpg  45%  (1.1 / 2.4 MB) -> 192.168.1.50
```

**`wifi-send-stop`** `( -- )`  
Stops the sender actor.

**`wifi-recv-start`** `( -- )`  
Starts the TCP receiver actor. Listens on the configured port.
```forth
wifi-recv-start
\ → + Receiver listening on port 9876
```

**`wifi-recv-stop`** `( -- )`  
Stops the receiver actor.

**`wifi-send-port`** / **`wifi-recv-port`**  
Variables that control send and receive ports (default 9876).
```forth
9999 wifi-send-port !
9999 wifi-recv-port !
```

Transfer protocol:  
Newline-delimited JSON header `{"v":1,"type":"file"|"text","name":"...","size":N}` + raw bytes payload.
Received files are saved to the current working directory.
Received text is printed directly in the REPL.

Complete two-machine example:
```forth
\ Machine A (sender):
s" wifi-send" load
wifi-send-start
s" 192.168.1.50" s" data.csv" wifi-send

\ Machine B (receiver):
s" wifi-send" load
wifi-recv-start
\ → + Received: data.csv (12345 bytes)
```

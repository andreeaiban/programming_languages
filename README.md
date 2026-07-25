# programming_languages

Coursework exploring core programming language theory — lexical analysis, syntax parsing, and grammar validation for Pascal — plus a systems-level exercise in array storage layout. Implemented across Java and C++.

---

## Pascal Lexical Analyzer (`Main1.java`)

Tokenizes Pascal source code and classifies every token by category.

**Approach:**
- Reads a Pascal source file line by line via `Scanner`
- Uses regular expressions to split input on whitespace, comments (`(* ... *)`), quoted strings, and special symbols
- Classifies each resulting token as: **reserved word**, **string**, **comment**, **digit sequence**, **identifier**, **special symbol**, or **unknown**
- Falls back to character-by-character validation when a token doesn't match any known category
- Outputs a numbered list of tokens alongside their classification

**Reserved words recognized:** the full Pascal keyword set — `and`, `array`, `begin`, `case`, `const`, `div`, `do`, and others.

---

## Pascal Syntax Parsers (`Main.java`, `Main2.java`)

Two parser implementations that validate whether a Pascal source file follows correct program structure — essentially a hand-written recursive-style syntax checker.

**Validates:**
- Program declaration starts with `PROGRAM` and ends with `END.`
- `VAR` section declarations against supported types (`STRING`, `BOOLEAN`, `INTEGER`, `DOUBLE`)
- Assignment statements using the `:=` operator
- Control structures: `IF`/`ELSE`, `FOR` loops, `WHILE` loops (via regex pattern matching on loop syntax and comparison operators)
- `Read`/`Write` I/O procedure calls
- Bracket, parenthesis, and quotation-mark pairing
- Comment syntax (`(* ... *)`)

**Design:** maintains three separate `ArrayList`s to track declared variables, functions, and procedures throughout parsing, so later statements can be checked against what's actually been declared (e.g. catching use of an undeclared variable) — the same forward-declaration tracking a real compiler front end needs.

**Known limitations** (noted honestly rather than glossed over): the main validation loop has a few logic gaps — some `else` branches are missing, which lets a handful of malformed inputs slip past unflagged, and the double-quote pairing check doesn't fully hold up. Good example of where a stricter finite-state approach would clean things up.

---

## Row-Major / Column-Major Matrix Converter (`316/main.cpp`)

A C++ program that reads matrix dimensions and elements from `text.txt`, converts between **row-major** and **column-major** storage order, and writes the result to `ArrayOutput.txt`.

**Core logic — index conversion via pointer arithmetic:**
```cpp
// Row-major linear index:    i * col + j
// Column-major linear index: j * row + i
```
Takes an element's position in a row-major layout and computes its corresponding linear index in column-major layout — the same reindexing problem that shows up in real numerical/graphics code when interfacing between languages with different default array layouts (e.g. C row-major vs. Fortran column-major).

**Also handles:**
- File I/O with error checking on both input and output streams
- Validation that each line contains enough elements for its stated dimensions (with a clean error message on mismatch, rather than a crash or silent corruption)
- Dynamic array allocation with `new[]` / `delete[]` — manual memory management, properly cleaned up
- Dual output to both console and file for verification

**Sample run (from actual test data):**
```
Input: 2 3 1 2 3 4 5 6        →  Row: 2  Col: 3
Row-major order:    1 2 3 4 5 6
Column-major order: 1 3 5
                     2 4 6

Input: 4 4 1 2 3 4 5 6 7 8    →  Row: 4  Col: 4
Error: Insufficient elements in the line
```

---

## What this repo demonstrates

- Lexical analysis / tokenization from first principles
- Grammar-driven syntax validation (recursive-descent-style parsing) against a real language spec (Pascal)
- Regex-based pattern matching for language constructs (loops, assignments, comments)
- Symbol-table-style tracking of variables/functions/procedures during parsing
- C++ pointer arithmetic and manual memory management
- File I/O and defensive error handling across two languages (Java and C++)

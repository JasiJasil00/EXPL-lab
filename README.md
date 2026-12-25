# EXPL-lab – Compiler Design Laboratory

A collection of compiler design laboratory exercises completed as part of the Compiler Design course at the **National Institute of Technology Calicut (NITC)**.

This repository explores the fundamentals of compiler construction using **C, Lex, Yacc, and the XSM machine simulator**. The exercises progress from lexical analysis and parsing to syntax tree construction, code generation, and execution on a simulated machine.

## Overview

The repository is organized into multiple stages, each introducing concepts involved in building a compiler.

### Technologies Used

- **C** – Compiler implementation and code generation
- **Lex / Flex** – Lexical analysis and tokenization
- **Yacc / Bison** – Grammar definition and syntax parsing
- **XSM** – Experimental machine simulator
- **SPL** – System Programmer's Language
- **Make** – Build automation

## Repository Structure

```text
EXPL-lab/
│
├── workdir/
│   ├── stage-0/
│   │   ├── Lex exercises
│   │   ├── Yacc exercises
│   │   └── Lex and Yacc expression parsing
│   │
│   ├── stage-1/
│   │   ├── Expression parsing
│   │   ├── Syntax tree construction
│   │   └── Initial code generation
│   │
│   ├── stage-2/
│   │   └── Expression evaluation and code generation
│   │
│   ├── stage-3/
│   │   ├── Labels and control-flow handling
│   │   └── Loop-related exercises
│   │
│   └── stage-4/
│       ├── Symbol table implementation
│       ├── Label management
│       ├── Code generation
│       └── Programming exercises
│
└── xsm_expl/
    ├── spl/
    ├── xsm/
    ├── xsm_dev/
    ├── xfs-interface/
    └── Makefile
```

*The structure above is a simplified overview; individual stages contain their own source files, scripts, and input programs.*

## Topics Explored

### 1. Lexical Analysis

- Understanding tokens and patterns.
- Writing lexical analyzers using Lex.
- Recognizing arithmetic expressions and language constructs.

### 2. Syntax Analysis

- Defining grammar rules using Yacc.
- Parsing arithmetic expressions.
- Understanding syntax-directed translation.
- Building expression trees.

### 3. Expression Evaluation and Code Generation

- Constructing and traversing syntax trees.
- Evaluating expressions.
- Generating target-machine instructions.
- Understanding the relationship between parsing and code generation.

### 4. Control Flow and Labels

- Working with labels and jumps.
- Exploring loop constructs such as `do-while`, `break`, and `continue`.
- Translating high-level control flow into lower-level instructions.

### 5. Symbol Tables and Compiler Organization

- Exploring symbol table implementation.
- Managing identifiers and labels.
- Organizing compiler components into separate modules.

## XSM Simulator and SPL

The `xsm_expl` directory contains supporting tools for experimenting with a simulated machine environment.

- **XSM:** Executes programs using a simulated machine architecture.
- **SPL:** A compiler for System Programmer's Language that translates SPL programs into machine code for XSM.
- **XFS Interface:** Provides interaction with the simulated filesystem.

These tools help connect compiler-generated code with machine-level execution.

## Setup and Execution

### Prerequisites

On Ubuntu or Debian:

```bash
sudo apt update
sudo apt install build-essential flex bison make
```

### Build the XSM tools

```bash
cd xsm_expl
make
```

### Build SPL

```bash
cd spl
make
```

### Compile an SPL program

```bash
./spl path-to-your-program
```

### Execute an XSM program

From the appropriate XSM directory, use:

```bash
./xsm -l path-to-library -e path-to-program --debug
```

Use the paths and working directory expected by the corresponding executable. Refer to the README files inside `xsm_expl` for additional details.

## Learning Outcomes

Through these exercises, the project explores:

- How source code is transformed into executable instructions.
- How Lex and Yacc work together in compiler construction.
- How syntax trees represent program structure.
- How compilers generate machine-level instructions.
- How symbol tables and labels support code generation.
- How a simulated machine executes generated programs.

## Academic Context

**Course:** Compiler Design Laboratory  
**Institution:** National Institute of Technology Calicut (NITC)  
**Author:** Muhammed Jasil

---

This repository serves as a practical exploration of compiler construction, from lexical analysis and parsing to code generation and simulated execution.

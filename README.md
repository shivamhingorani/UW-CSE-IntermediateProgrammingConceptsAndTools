# CSE 374: Intermediate Programming Concepts and Tools

**Institution:** University of Washington  
**Term:** Fall 2020

---

## About the Course

CSE 374 bridges introductory programming and systems-level software engineering. The course is organized around the tools and concepts that professional software developers rely on every day but that most introductory courses skip: the Unix shell, compiled systems languages, manual memory management, and the build infrastructure that holds large codebases together. Each assignment is a standalone project that builds genuine, working software — a real command-line tool, a real compiled program, a real data pipeline.

A recurring theme is that understanding the tool means understanding the model underneath it: why shell pipelines compose the way they do, why C requires manual memory management, why a binary search over a sorted dictionary is fast in a way that a hash table lookup is not.

---

## Topics Covered

### Unix Shell and Shell Scripting
The course opens with the Unix shell as both an interactive environment and a programming language. The first assignment builds two utility scripts: `sortpeople.sh`, which extracts last names from a structured names file and pipes them through `sort` and `uniq`; and `search.sh`, which counts occurrences of one or more search terms across a file using `grep`. The focus is on the core Unix philosophy — small programs that do one thing, composed through pipes — and on the mechanics of shell variables, loops, positional parameters, and command substitution.

### Systems Measurement and Data Pipelines
The second assignment constructs a multi-stage measurement pipeline that scrapes course listing URLs, downloads each page with `wget`, and records byte counts to study how page size varies across UW department course listings. The pipeline spans three scripts — `getcourses` (URL extraction from an HTML index), `perform-measurement` (timed `wget` retrieval), and `run-analysis` (pipeline driver and statistics) — plus an `R` script that produces a scatterplot of the results. The assignment practices chaining programs through files and pipes, handling subprocess output, and visualizing empirical data.

### Systems Programming in C
The middle of the course is a deep dive into C, the language that underlies most operating systems, databases, and runtime environments. The emphasis is on the programming model C exposes: manual memory management with `malloc`/`free`, pointer arithmetic, null-terminated strings, and the direct relationship between source code and machine behavior.

**Assignment 3** implements `myfgrep`, a subset of the Unix `fgrep` utility that searches files for fixed-string patterns. The implementation uses `fgets` for line-by-line reading, `strstr` for substring matching, and flag parsing (`-i` for case-insensitive, `-n` for line numbers) — covering the basics of C I/O, string handling, and command-line argument processing.

**Assignment 4** builds a multi-file spell checker composed of three modules: `Utils.c/h` (a word tokenizer that strips punctuation and lowercases input), `SpellChecker.c/h` (a binary search over a sorted dictionary loaded into a heap-allocated array), and `count_typos.c` (the main driver). The project is compiled with a `Makefile` that tracks dependencies, and it demonstrates how C programs are structured across multiple translation units with separate compilation and linking.

### Object-Oriented Systems Programming in C++
The final assignment moves to C++ and introduces object-oriented design at the systems level: abstract base classes, virtual dispatch, operator overloading, and `shared_ptr` for memory-safe reference counting.

**Assignment 5** implements an expression tree class hierarchy: an abstract `Expr` base class with concrete subclasses `Num` (constants), `Var` (variables), `Sum` (addition), `Prod` (multiplication), and `Pow` (exponentiation). Each node supports symbolic evaluation and string serialization. Arithmetic operators (`+`, `*`) are overloaded to construct tree nodes naturally from C++ expressions. A plotting pipeline serializes evaluated expressions to CSV and calls a Python script (`plot_png.py`) to produce visualizations.

---

## Repository Structure

```
CSE 374/
├── hw1/    Unix shell scripting: sortpeople, word search
├── hw2/    Shell pipeline: web scraping, measurement, R visualization
├── hw3/    C: fgrep implementation (myfgrep)
├── hw4/    C: spell checker with binary search dictionary
└── hw5/    C++: expression tree with operator overloading and plotting
```

Each subdirectory is a public wrapper containing a README and a private `src/` submodule with the source code and submission materials.

---

## Tech Stack

| Tool | Purpose |
|---|---|
| Bash / POSIX sh | Shell scripting (hw1, hw2) |
| C | Systems programming: strings, I/O, memory, multi-file projects (hw3, hw4) |
| C++ | Object-oriented systems programming: classes, virtual dispatch, operator overloading (hw5) |
| Make | Build system for C and C++ projects |
| R | Statistical computing and visualization (hw2) |
| Python | Plotting helper for expression tree output (hw5) |
| wget | HTTP retrieval in shell pipeline (hw2) |

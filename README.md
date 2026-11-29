**English** · [Português](README.pt-BR.md)

# FGA-Codes

**A collection of my exercises and assignments from my first semesters of Software Engineering at UnB.**

![Status: completed](https://img.shields.io/badge/status-completed-16a34a)
![UnB · FGA · 2018–2019](https://img.shields.io/badge/UnB%20%C2%B7%20FGA%20%C2%B7%202018%E2%80%932019-003366)

## Goal

I kept this repository from October 2018 to December 2019 as a place for everything I solved in my early courses at the University of Brasília (UnB), Gama campus (FGA), Software Engineering: Data Structures 1 and 2, Computer Architecture Fundamentals, Python, and practice problems from the URI Online Judge. It's archived and no longer updated.

## What's covered

| Folder | Topics |
|---|---|
| `ED1/algoritmos` | *Estruturas de Dados 1* (Data Structures 1): sequential and binary search, bubble, selection and insertion sort, stacks, singly and doubly linked lists (C and C++). |
| `ED1/prova-teorica`, `ED1/prova3` | Practice exams: counting words in text files, merging sorted vectors, and four exam questions (A–D). |
| `ED2/Implementações` | *Estruturas de Dados 2* (Data Structures 2): binary tree, linked list, and a hash table with division, multiplication and folding hash functions and open addressing. |
| `ED2/Exercicios - Lista`, `ED2/Prova` | Exercise lists, a practical assignment with notes (`Dicas.md`), problem statements in PDF and an exam problem (merging 8 arrays). |
| `FAC` | *Fundamentos de Arquitetura de Computadores* (Computer Architecture Fundamentals): MIPS assembly exercises for SPIM, a recursive factorial, square root by bisection written in C++ and then in MIPS, and a MIPS instruction cheat sheet (`instrucoes.md`). |
| `Python` | Basic Python exercises and plotting classes with matplotlib: scatter plots, a boxplot, Brazil's population growth from 1980 to 2016 (DataSUS CSV), and a DNA dinucleotide frequency heatmap written to HTML from FASTA files. |
| `Uri` | 55 beginner problems from the URI Online Judge (now beecrowd), numbers 1047 to 1159, in C++. |

## Credits

The ED1 exercises and algorithms are based on these repositories:

- [Matheus Faria / TEP](https://github.com/MatheusFaria/TEP)
- [Edsom Jr / TEP](https://github.com/edsomjr/TEP)

The ED2 exercises and algorithms are based on material by:

- [Prof. Bruno Ribas](http://www.brunoribas.com.br)

## What I learned

- The basics of C and C++: pointers, structs, dynamic memory and the STL.
- How the classic data structures work inside, because I had to write them myself.
- How code becomes machine instructions, by writing the same algorithm in C++ and in MIPS assembly.
- My first data visualizations in Python, reading CSV and FASTA files by hand.

## Looking back

- In `Python/exercises.py`, the quadratic formula divides by `2*a` without parentheses (`/2*a`), so it computes `(-b ± √Δ) / 2 · a` instead of dividing by `2a`.
- There's no build setup or tests: each file is compiled and checked by hand. Today I'd add a small script that runs each solution against sample inputs.

## Stack

C · C++ · MIPS assembly (SPIM) · Python · matplotlib

## Run locally

Each file is independent. Some examples:

```bash
# C / C++
g++ -o prog Uri/uri1047.cpp && ./prog

# ED1 practice exam 2 (compiles main.cpp with the given implementation)
cd ED1/prova-teorica/P2_13 && ./build_and_run.sh p2.cpp

# MIPS, with the SPIM simulator
spim -file FAC/fat.spim

# Python (run from the folder, the scripts use relative paths)
cd Python/GraphClasses && python3 PopulateGrowth.py
```

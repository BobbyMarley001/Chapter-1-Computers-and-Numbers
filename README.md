# Computers and Numbers – Chapter 1  
*From **Math for Programmers** by Ronald T. Kneusel*  

[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)  
[![Python](https://img.shields.io/badge/Python-3.9%2B-blue)](https://python.org)  
[![C](https://img.shields.io/badge/C-GCC-green)](https://gcc.gnu.org)  

---

> **“The purpose of computing is insight, not numbers.”**  
> — *Richard Hamming (1915–1998)*

---

## Overview

This repository contains **code, examples, and explanations** from **Chapter 1: Computers and Numbers** of *Math for Programmers*.  

It explores the **fundamental interface between mathematics and computers** — how numbers are **represented, stored, and manipulated** in memory.

> **Perfect for:**  
> - Programmers curious about *why* `0.1 + 0.2 != 0.3`  
> - Systems engineers diving into binary  
> - AI/ML devs needing floating-point precision  
> - Students learning CS foundations  

---

## Table of Contents

- [Number Bases](#number-bases)
- [Integer Representation](#integer-representation)
- [Floating-Point (IEEE 754)](#floating-point-ieee-754)
- [Round-Off Error Demo](#round-off-error-demo)
- [NaN & Infinity](#nan--infinity)
- [Code Examples](#code-examples)
- [Run the Demos](#run-the-demos)
- [Key Takeaways](#key-takeaways)
- [Further Reading](#further-reading)

---

## Number Bases

| Base | Name       | Digits       | Example |
|------|------------|--------------|---------|
| 2    | Binary     | `0,1`        | `1011₂ = 11` |
| 8    | Octal      | `0–7`        | `1234.567₈ ≈ 668.73` |
| 16   | Hex        | `0–9,A–F`    | `0xDEAD = 57005` |

### Conversions

```python
# Python: Any base to decimal
int('11011', 2)   # → 27
int('11011', 8)   # → 4617
int('11011', 16)  # → 69649

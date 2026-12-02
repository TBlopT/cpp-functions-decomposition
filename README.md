# C++ Fundamentals: Functions & Decomposition

![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![Make](https://img.shields.io/badge/build-Make-427819?style=flat-square&logo=gnu&logoColor=white)
![Doxygen](https://img.shields.io/badge/docs-Doxygen-2C4AA8?style=flat-square)

Small command-line programs focused on splitting problems into functions, each with its own Makefile and Doxygen configuration.

| Program | What it does |
|---------|--------------|
| `function-example` | basic function usage |
| `change-case` | swaps upper and lower case in a string |
| `random-numbers` | random real number in a range given by CLI arguments |
| `floating-point-comparison` | compares doubles safely with a tolerance |
| `triangle-area` | validates a triangle and computes its area with Heron's formula |
| `digits` | counts the digits of a number |
| `numberdigits` | factorial and digit helpers |
| `descompose` | converts seconds into hours, minutes and seconds |

## Build

```bash
cd ejercicios/Ejercicio2
make
./change-case
doxygen Doxyfile   # generate the documentation
```

## Context

Lab assignment for *Informática Básica* (2024-25), B.Sc. Computer Engineering, Universidad de La Laguna.

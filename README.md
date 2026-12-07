# Goldbach Refactoring

Refactoring exercise from my training at MSIT (Master School Institute of Technology): a messy script that
checks Goldbach's conjecture, rewritten following PEP 8 and split into small,
well-named functions.

Goldbach's conjecture: every even number greater than 2 is the sum of two
prime numbers.

## Features

- Finds all prime pairs that add up to the entered even number
- No duplicate pairs (e.g. only `3 + 7`, not also `7 + 3`)
- Input validation for non-integers, odd numbers and numbers below 4
- Asks again until you enter `q` to quit

## Run

```bash
python main.py
```

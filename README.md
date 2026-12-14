# Targeted Polynomial Ramification

Targeted polynomial ramification is the deliberate construction of number-field polynomials for which selected primes have prescribed ramification, index, or bad-prime behavior.

In number-field-sieve terminology, “bad” primes are not necessarily undesirable. If a prime divides the polynomial discriminant or otherwise belongs to the terminal exceptional set, its ideal arithmetic may be absorbed by certificate metadata rather than requiring ordinary large-prime descent. Targeted ramification asks whether this can be turned from an accident into a design variable.

## Core idea

Choose perturbations in an exact-value kernel so that:

1. the value at a selected atom is preserved exactly;
2. selected support primes divide the polynomial discriminant;
3. the polynomial remains irreducible and primitive;
4. the target modular evaluation remains consistent.

Finite toy cubic experiments have shown cases where every tested odd support prime was controlled in this way while exact target evaluation and parent norm were preserved.

## What is novel

The individual ingredients—discriminants, ramification, and polynomial selection—are classical. The potentially new mechanism is their use as a **targeted implantation primitive**: move the cost of many large-prime ideal occurrences into a controlled exceptional-prime regime rather than treating ramification only as a nuisance.

## Limitations

This is not a factoring algorithm. The following questions dominate the cost:

- coefficient and discriminant growth;
- legality of replacing fields during streamed descent;
- certificate and squareclass bookkeeping at bad primes;
- matrix-rank cost when many controlled fields are needed;
- asymptotic probability of satisfying simultaneous local constraints.

## Open problems

1. Prove a counting theorem for simultaneous targeted ramification constraints.
2. Determine when bad-prime absorption is cheaper than large-prime descent.
3. Construct families with bounded coefficient overhead.
4. Clarify the precise algebraic certificate format needed for soundness.

## Scope

This repository presents a standalone mathematical mechanism and open research program. It contains no end-to-end break implementation.

## Collaboration

Agent-facing instructions are in `AGENTS.md`. The central machine-readable task map, benchmark pipeline, and cross-repository index are at [prime-factorization-experiment](https://github.com/Thpow/prime-factorization-experiment). Contributions should be exact, reproducible, and explicit about what is not proved.

## Keywords

number theory, integer factorization, number field sieve, algebraic number theory, lattice methods, quadratic forms

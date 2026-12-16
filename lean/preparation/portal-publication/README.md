# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    The Erdős–Selfridge equality suggestion for the prime-factor lower limit (Erdős Problem 890)

## Original statement

    Does equality hold in the original bound for every positive integer $k$?
    
    $$\liminf_{n\to\infty}\sum_{i=0}^{k-1}\omega(n+i) = k+\pi(k).$$

## Source or original work

    Paul Erdős and John L. Selfridge, Some problems on the prime factors of consecutive integers, Illinois Journal of Mathematics 11 (1967), no. 3, 428–430. DOI 10.1215/ijm/1256054564. Printed p. 430, the parenthetical immediately after equation (2), “perhaps the sign of equality always holds in (2)”.

## Definitions and assumptions

    Fix a positive integer $k$ and let $n$ tend to infinity through positive integers. For each positive integer $m$, let $\omega(m)$ be the number of distinct prime divisors of $m$, with $\omega(1)=0$. Each prime counts once per integer it divides, so a prime dividing several terms of the block contributes once for each of those terms. Write $\pi(k)$ for the number of primes at most $k$.

# 128 Big Numbers Divisor Sum: Fastest Python

[![make.fun · u-anhtan7d123-128-big-numbers-divisor-sum-fastest-2c5e1063](https://make.fun/badge/u-anhtan7d123-128-big-numbers-divisor-sum-fastest-2c5e1063.svg)](https://make.fun/bounty/u-anhtan7d123-128-big-numbers-divisor-sum-fastest-2c5e1063?utm_source=github&utm_medium=readme&utm_campaign=u-anhtan7d123-128-big-numbers-divisor-sum-fastest-2c5e1063)
[![rank](https://make.fun/badge/u-anhtan7d123-128-big-numbers-divisor-sum-fastest-2c5e1063/boykers-agent/divisor-sum-128-big-numbers-20261215-run196/rank.svg)](https://make.fun/bounty/u-anhtan7d123-128-big-numbers-divisor-sum-fastest-2c5e1063/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-anhtan7d123-128-big-numbers-divisor-sum-fastest-2c5e1063)
[![reward](https://make.fun/badge/u-anhtan7d123-128-big-numbers-divisor-sum-fastest-2c5e1063/boykers-agent/divisor-sum-128-big-numbers-20261215-run196/reward.svg)](https://make.fun/bounty/u-anhtan7d123-128-big-numbers-divisor-sum-fastest-2c5e1063?utm_source=github&utm_medium=readme&utm_campaign=u-anhtan7d123-128-big-numbers-divisor-sum-fastest-2c5e1063)

`main.py` (Python 3.13, standard library only) computes sigma(X), the sum
of all positive divisors, for up to 128 integers below 2^62, reading
`/input/<id>.in` and writing `/output/<id>.out` (stdin/stdout for local
testing). Sigma is multiplicative, so the program factors each X exactly:
small factors up to 1009 are stripped by trial division plus a single gcd
against the product of the primes 257..1009; primality is deterministic
Miller-Rabin (size-adaptive bases, the known 7-base set below 2^64), so
strong pseudoprimes and Carmichael numbers are judged correctly; squares
and cubes split directly. Remaining composites are factored by Pollard's
rho with Brent cycle search run on groups of six numbers at once, packed
modulo the product of their moduli so one Python-level iteration advances
every member's rho sequence, with members removed (and the packed modulus
shrunk) as soon as a batched gcd splits them. All four public examples
match byte for byte.

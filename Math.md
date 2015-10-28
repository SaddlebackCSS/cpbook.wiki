## Mathematics

- [The Algorithmist](http://www.algorithmist.com/index.php/Category:Number_Theory)


### Prime Numbers

A number `N` is *prime* if its only divisors are 1 and `N`.

A number `N` can be determined to be prime using the following:

- If `N` is even, it is not prime (unless it is 2).
- If `N` is odd, attempt to divide it by every **odd** number in `[3, sqrt(N)]`.
  If it is divisible by any such number, it is not prime.
    - A slight improvement is to divide `N` by every **prime** number in `[3, sqrt(N)]`.
      This requres an existing list of prime numbers.


#### Sieve of Eratosthenes

The Sieve of Eratosthenes is used to generate a list of prime numbers less than `N`.

Start by considering all numbers in `[2, N]` to be *possibly* prime.
Then, for each number `n` in the list, mark `n` as prime and remove all
multiples of `n`, starting with `n * n`.

- [Wikipedia](https://en.wikipedia.org/wiki/Sieve_of_Eratosthenes)
- [The Algorithmist](http://www.algorithmist.com/index.php/Prime_Sieve_of_Eratosthenes)


#### Prime Factorization

A naive approach to find the prime factors of `N` is to generate a list of prime
numbers smaller than `N` and check which ones divide `N`, *without* modifying `N`.
A faster approach is to divide `N` by its smallest prime factor, then find the
prime factors of the quotient.

### Greatest Common Divisor (GCD) & Least Common Multiple (LCM)

- [GCD](https://en.wikipedia.org/wiki/Greatest_common_divisor)
    - [Euclidean Algorithm](https://en.wikipedia.org/wiki/Euclidean_algorithm)
    - [Euclidean Algorithm](http://www.algorithmist.com/index.php/Euclidean_algorithm)
- [LCM](https://en.wikipedia.org/wiki/Least_common_multiple)
- [LCD](https://en.wikipedia.org/wiki/Lowest_common_denominator)


### [Euler's Totient (Phi) Function](https://en.wikipedia.org/wiki/Euler%27s_totient_function)

Two numbers are *relatively* prime if their GCD is 1.

The Phi function is used to calculate how many numbers less than `N` are
relatively prime to `N`. It is expressed as:

`phi(N) = N * product( 1-(1/pf) for pf in prime_factors(N) )`

- [Euler's Phi function](http://www.algorithmist.com/index.php/Euler%27s_Phi_function)


### Extended Euclid: Solving Linear Diophantine Equation

- [Diophantine Equation](https://en.wikipedia.org/wiki/Diophantine_equation)
- [Extended Euclidean Algorithm](https://en.wikipedia.org/wiki/Extended_Euclidean_algorithm)
- [Extended Euclidean Algorithm](http://www.algorithmist.com/index.php/Extended_Euclidean_algorithm)


### [Modular Arithmetic](https://en.wikipedia.org/wiki/Modular_arithmetic)
### Fibonacci Numbers
### Factorial
### Java's [BigInteger](http://docs.oracle.com/javase/7/docs/api/java/math/BigInteger.html) Class
### [Combinatorics](https://en.wikipedia.org/wiki/Combinatorics)

Combinatorics deals with counting the number of ways something can be done.

- [Permutations](https://en.wikipedia.org/wiki/Permutations)
- [Combinations](https://en.wikipedia.org/wiki/Combinations)
- [Partition of a set](https://en.wikipedia.org/wiki/Partition_of_a_set)
- [Catalan Numbers](https://en.wikipedia.org/wiki/Catalan_number) **(Applicable to many, many problems!!)**
- [The Twelvefold Way](https://en.wikipedia.org/wiki/Twelvefold_way)

### [Cycle-Finding](https://en.wikipedia.org/wiki/Cycle_detection)
### Existing (or Fictional) Sequences and Number Systems

These are generally ad-hoc.

### [Probability Theory](https://en.wikipedia.org/wiki/Probability_theory)

### [Linear Algebra](https://en.wikipedia.org/wiki/Linear_algebra)

- [Gaussian elimination](https://en.wikipedia.org/wiki/Gaussian_elimination) can be used to solve systems of equations.


### Other

- [Chinese remainder theorem](https://en.wikipedia.org/wiki/Chinese_remainder_theorem)
- [Pascal's triangle](https://en.wikipedia.org/wiki/Pascal%27s_triangle)
- [Sprague-Grundy theorem](https://en.wikipedia.org/wiki/Sprague%E2%80%93Grundy_theorem)



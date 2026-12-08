# 40 · Math Basics (GCD, Modular Arithmetic, Sieve)

> **Stage:** 08 Advanced & Specialised · **Importance:** 🟡 Medium · **Prerequisites:** Big-O
> **Status:** ✅ Content ready

[⬅ Stage overview](../README.md) · [Practice problems ➡](problems.md)

---

## 1. What is it?

A small toolkit of number theory that keeps showing up in coding problems:

| Tool | What it does | Cost |
|---|---|---|
| **GCD / LCM** | Greatest common divisor / least common multiple (Euclid's algorithm) | O(log min(a, b)) |
| **Modular arithmetic** | Work with remainders, `x mod m`, to keep huge numbers small | O(1) per operation |
| **Fast exponentiation** | `aⁿ mod m` by repeated squaring | O(log n) |
| **Modular inverse** | "Division" under a prime modulus: `a⁻¹ = a^(p−2) mod p` | O(log p) |
| **Primality test** | Trial division up to √n | O(√n) |
| **Sieve of Eratosthenes** | All primes up to n at once | O(n log log n) |
| **Prime factorisation** | Break n into primes (trial division or smallest-prime-factor sieve) | O(√n) or O(log n) with SPF |
| **Combinatorics mod p** | `nCr mod p` with precomputed factorials | O(n) setup, O(1) per query |

Why it matters: "**return the answer modulo 10⁹ + 7**" appears in a huge number of counting problems, and GCD / primes / digit tricks appear in many Easy–Medium problems.

## 2. Real-life example (daily things)

**Tiling a floor (GCD).** Your room is 12 ft × 18 ft, and you want the **largest square tile** that fits exactly with no cutting. That's gcd(12, 18) = **6 ft**. Euclid's trick: a 12 × 18 room can be reduced to 12 × 6 (cut off a 12 × 12 square), then 6 × 6. Done.

**Two buses meeting again (LCM).** Bus A leaves the depot every 12 minutes, bus B every 18 minutes. They both leave at 9:00. When do they next leave together? lcm(12, 18) = **36 minutes**, at 9:36.

**Clock arithmetic (modular).** It's 10 o'clock. What time is it 15 hours later? (10 + 15) mod 12 = **1 o'clock**. A clock face *is* arithmetic mod 12. The days of the week are mod 7: "100 days from Monday" is 100 mod 7 = 2 days after Monday, so a **Wednesday**.

**Why "mod 10⁹ + 7"?** The number of ways to climb 1000 stairs has about 209 digits. Instead of carrying huge numbers, problems ask for the remainder mod a big prime. It's like a car's odometer that rolls over: you keep only the last digits, and the arithmetic still works.

**Sieve of Eratosthenes = crossing out a times table.** Write 2 to 100 on a sheet. Circle 2 and cross out every 2nd number. Circle 3 (the next uncrossed one) and cross out every 3rd. Continue. Whatever survives uncrossed is prime. Kids do this in school; it's one of the oldest algorithms (about 240 BC).

**Doubling paper (fast power).** Folding a sheet in half doubles its thickness. After 10 folds it's 2¹⁰ = 1024 layers. You don't multiply by 2 ten times to know that: 2¹⁰ = (2⁵)² = ((2²)² · 2)². Repeated squaring gets there in ~log₂ n steps.

## 3. How it works (internals)

### Euclid's GCD

`gcd(a, b) = gcd(b, a mod b)`, and `gcd(a, 0) = a`.

```
gcd(48, 18) → gcd(18, 12) → gcd(12, 6) → gcd(6, 0) = 6
```
Why it works: any common divisor of a and b also divides `a − k·b`, and so `a mod b`. The numbers shrink at least by half every two steps, so it's O(log min(a, b)).

`lcm(a, b) = a // gcd(a, b) * b` (divide first to keep the numbers small).

### Modular arithmetic rules

```
(a + b) mod m = ((a mod m) + (b mod m)) mod m
(a − b) mod m = ((a mod m) − (b mod m) + m) mod m    ← Python's % is already non-negative
(a × b) mod m = ((a mod m) × (b mod m)) mod m
(a ÷ b) mod m ≠ (a mod m) ÷ (b mod m)                ← division needs the modular inverse
```
Take the mod **after every operation** in a loop, not only at the end. In Python, integers never overflow, but huge integers are slow. In Java/C++, not taking the mod causes overflow.

### Fast exponentiation (binary exponentiation)

```
aⁿ = (a^(n/2))²        if n even
aⁿ = a · (a^(n−1))     if n odd
```
Iteratively: walk the bits of n. Square `a` each step, and multiply it into the result when the current bit is 1. Python's built-in `pow(a, n, m)` does exactly this.

### Modular inverse

If p is prime and a isn't a multiple of p, **Fermat's little theorem** says `a^(p−1) ≡ 1 (mod p)`, so `a⁻¹ ≡ a^(p−2) (mod p)`. In Python 3.8+: `pow(a, -1, p)` (which also works for any modulus coprime to a).

### Sieve of Eratosthenes

```
is_prime = [True] * (n + 1); is_prime[0] = is_prime[1] = False
for i from 2 while i*i <= n:
    if is_prime[i]:
        cross out i*i, i*i + i, i*i + 2i, ... ≤ n
```
Start crossing at **i²**, since smaller multiples were already crossed out by smaller primes. Only loop i up to **√n**.

### Counting digits, sums, and other tricks

- Last digit: `n % 10`; drop the last digit: `n // 10`.
- Number of digits: `len(str(n))`.
- Sum 1..n = `n(n+1)/2`. This is often used to find a missing number.
- `n` is a power of two ⇔ `n > 0 and n & (n − 1) == 0` (topic 13).
- Trailing zeros of n! = the count of factors of 5: `n//5 + n//25 + n//125 + …`.

## 4. Operations & Complexity

| Operation | Time | Notes |
|---|---|---|
| `gcd(a, b)` (Euclid) | O(log min(a, b)) | `math.gcd`, `math.lcm` (3.9+) |
| `pow(a, n, m)` | O(log n) | Built in |
| Modular inverse | O(log m) | `pow(a, -1, m)` (3.8+) |
| Primality by trial division | O(√n) | Fine for n ≤ 10¹² |
| Sieve up to n | O(n log log n) time, O(n) space | Fine for n ≤ 10⁷ |
| Factorise with trial division | O(√n) | |
| Factorise with an SPF sieve | O(log n) per number after an O(n) sieve | For many queries |
| nCr mod p with factorial tables | O(n) setup, O(1) per query | |

## 5. When to use / When not to

✅ **Use these tools when:**
- The problem says "return the answer **modulo 10⁹ + 7**": take the mod after every addition/multiplication.
- "Largest common…", "fits exactly", "repeat until equal", "fractions in lowest terms" → **GCD**.
- "When do cycles line up?" → **LCM**.
- "Count primes", "prime factors", "is prime" for many numbers → **sieve**.
- Huge powers (`2^(10¹⁸)`), or matrix powers for Fibonacci-like recurrences → **fast exponentiation**.
- Combinations/permutations counted mod p → **factorials + inverses**.

❌ **Don't:**
- Divide under a modulus with `/` or `//`. Use the modular inverse (only valid when the divisor is coprime to the modulus).
- Sieve up to 10¹² (memory): use trial division up to √n instead, or a segmented sieve.
- Use floating point for exact integer maths (`math.sqrt(n)` can be off for big n; prefer `math.isqrt`).
- Reach for a formula when n is tiny and a direct loop is clearer.

## 6. Common patterns

| Pattern | Idea | Example problems |
|---|---|---|
| **GCD of an array / strings** | Fold `gcd` over the values; strings: `s + t == t + s` | 1979, 1071 |
| **Count primes** | Sieve | 204 |
| **Ugly numbers** | Only factors 2, 3, 5 | 263, 264 |
| **Digit manipulation** | `% 10`, `// 10`, watch overflow | 7, 9, 202, 258 |
| **Power / fast exponentiation** | Repeated squaring, negative exponents | 50 Pow(x, n), 372 |
| **Factorial zeros** | Count factors of 5 | 172 |
| **Missing number** | Sum formula or XOR | 268 |
| **Modular counting** | mod after each step | 1922 Count Good Numbers |
| **Water jug / Bézout** | Reachable amounts are multiples of gcd | 365 |
| **Base conversion** | Repeated division | 168, 171, 504 |

## 7. Code template (Python)

```python
import math

MOD = 10**9 + 7


# ---------- 1. GCD / LCM ----------
def gcd(a, b):
    while b:
        a, b = b, a % b
    return abs(a)


def lcm(a, b):
    return a // gcd(a, b) * b if a and b else 0


def gcd_of_strings(s, t):                    # LC 1071
    if s + t != t + s:
        return ""
    return s[:gcd(len(s), len(t))]


# ---------- 2. Fast exponentiation ----------
def power_mod(a, n, m):
    result, a = 1, a % m
    while n:
        if n & 1:                            # current bit set → multiply in
            result = result * a % m
        a = a * a % m                        # square for the next bit
        n >>= 1
    return result


def my_pow(x, n):                            # LC 50: floats, negative n
    if n < 0:
        x, n = 1 / x, -n
    result = 1.0
    while n:
        if n & 1:
            result *= x
        x *= x
        n >>= 1
    return result


# ---------- 3. Primes ----------
def is_prime(n):
    if n < 2:
        return False
    if n % 2 == 0:
        return n == 2
    for d in range(3, math.isqrt(n) + 1, 2):
        if n % d == 0:
            return False
    return True


def sieve(n):
    """List of primes < n (LC 204 counts them)."""
    if n < 3:
        return []
    is_p = bytearray([1]) * n
    is_p[0] = is_p[1] = 0
    for i in range(2, math.isqrt(n - 1) + 1):
        if is_p[i]:
            is_p[i * i::i] = bytearray(len(range(i * i, n, i)))   # cross out from i²
    return [i for i in range(n) if is_p[i]]


def prime_factors(n):
    factors, d = [], 2
    while d * d <= n:
        while n % d == 0:
            factors.append(d)
            n //= d
        d += 1
    if n > 1:
        factors.append(n)                    # leftover prime > √(original n)
    return factors


def smallest_prime_factor_table(n):
    spf = list(range(n + 1))
    for i in range(2, math.isqrt(n) + 1):
        if spf[i] == i:                      # i is prime
            for j in range(i * i, n + 1, i):
                if spf[j] == j:
                    spf[j] = i
    return spf


# ---------- 4. nCr mod p with factorials + inverses ----------
def make_ncr(max_n, mod=MOD):
    fact = [1] * (max_n + 1)
    for i in range(1, max_n + 1):
        fact[i] = fact[i - 1] * i % mod
    inv_fact = [1] * (max_n + 1)
    inv_fact[max_n] = pow(fact[max_n], mod - 2, mod)    # Fermat inverse
    for i in range(max_n, 0, -1):
        inv_fact[i - 1] = inv_fact[i] * i % mod

    def ncr(n, r):
        if r < 0 or r > n:
            return 0
        return fact[n] * inv_fact[r] % mod * inv_fact[n - r] % mod

    return ncr


# ---------- 5. Small classics ----------
def trailing_zeroes(n):                      # LC 172
    count = 0
    while n:
        n //= 5
        count += n
    return count


def count_good_numbers(n):                   # LC 1922: even index 5 choices, odd 4
    return pow(5, (n + 1) // 2, MOD) * pow(4, n // 2, MOD) % MOD


def reverse_int(x):                          # LC 7: 32-bit overflow → 0
    sign = -1 if x < 0 else 1
    r = int(str(abs(x))[::-1]) * sign
    return r if -2**31 <= r <= 2**31 - 1 else 0


if __name__ == "__main__":
    assert gcd(48, 18) == 6 == math.gcd(48, 18) and gcd(7, 0) == 7
    assert lcm(12, 18) == 36 == math.lcm(12, 18)
    assert gcd_of_strings("ABCABC", "ABC") == "ABC" and gcd_of_strings("LEET", "CODE") == ""
    assert power_mod(2, 10, 1000) == 24 and power_mod(3, 200, MOD) == pow(3, 200, MOD)
    assert abs(my_pow(2.0, -2) - 0.25) < 1e-12 and abs(my_pow(2.1, 3) - 9.261) < 1e-9
    assert [n for n in range(20) if is_prime(n)] == [2, 3, 5, 7, 11, 13, 17, 19]
    assert sieve(20) == [2, 3, 5, 7, 11, 13, 17, 19] and len(sieve(10)) == 4 and sieve(2) == []
    assert prime_factors(360) == [2, 2, 2, 3, 3, 5] and prime_factors(97) == [97]
    spf = smallest_prime_factor_table(100)
    assert spf[91] == 7 and spf[97] == 97 and spf[64] == 2
    ncr = make_ncr(1000)
    assert ncr(5, 2) == 10 and ncr(10, 0) == 1 and ncr(3, 5) == 0
    assert ncr(1000, 500) == math.comb(1000, 500) % MOD
    assert pow(3, -1, 7) == 5 and 3 * 5 % 7 == 1         # modular inverse
    assert trailing_zeroes(25) == 6 and trailing_zeroes(3) == 0
    assert count_good_numbers(1) == 5 and count_good_numbers(4) == 400
    assert reverse_int(123) == 321 and reverse_int(-120) == -21 and reverse_int(1534236469) == 0
    print("all math basics examples passed")
```

## 8. Pitfalls & edge cases

- **Taking the mod only at the end.** Intermediate values can get huge (slow in Python, overflow elsewhere). Take `% MOD` after every multiplication and addition.
- **Subtraction under a modulus.** In C++/Java, `(a - b) % m` can be negative. In Python `%` is always non-negative for positive m, but write `(a - b) % m` explicitly, not `a % m - b % m`.
- **Division under a modulus.** You can't just divide. Multiply by the modular inverse, which exists only if gcd(b, m) = 1.
- **Sieve boundaries.** Is the problem asking for primes **less than** n (204) or **up to** n? Off-by-one here is common.
- **Starting the sieve's inner loop at 2i** instead of i² works but wastes time. Looping the outer i past √n is wasted too.
- **`math.sqrt` precision.** For large n, `int(math.sqrt(n))` can be off by one. Use `math.isqrt`.
- **gcd with 0 and negatives.** `gcd(a, 0) = |a|`. `gcd(0, 0)` is 0 by convention.
- **32-bit overflow problems** (7 Reverse Integer, 8 atoi). Python ints don't overflow, so you must check the range yourself.
- **Floating point for exact answers.** `pow(2, 0.5)` and similar are approximations. Keep exact maths in integers.
- **Pow(x, n) with negative n.** Invert x and negate n. Use `-n` safely (Python has no INT_MIN issue).

## 9. Quick revision (cheat sheet)

```
gcd(a, b) = gcd(b, a % b), gcd(a, 0) = a       O(log)   lcm = a // gcd * b
(a+b)%m, (a*b)%m: mod after EVERY step          MOD = 10**9 + 7 (prime)
Division mod p: a * pow(b, p-2, p) % p  or  pow(b, -1, p)
Fast power: square a each step, multiply into result when the bit is 1 → pow(a, n, m)
Prime test: trial divide up to isqrt(n)          O(√n)
Sieve: cross out from i*i, outer i ≤ √n          O(n log log n)
Factorise: divide by d while d*d ≤ n; leftover > 1 is prime
nCr mod p: fact[], inv_fact[] precomputed → O(1) per query
n! trailing zeros: n//5 + n//25 + ...
Power of two: n > 0 and n & (n-1) == 0
```

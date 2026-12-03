# How the zeros of zeta rebuild the primes

The Riemann zeta function can be written as a product over the primes. Because of that, each of its zeros contributes one wave, and adding the waves to a smooth curve reproduces the prime staircase exactly.

Study notes on ["How Claude Solved the Riemann Hypothesis"](https://www.youtube.com/watch?v=a6JGJPRALl0) by Sohil Rathi, roughly 2:29 to 4:55.

**Contents**

| # | Section | Question it answers |
|---|---|---|
| 1 | [Zeta adds up arrows that spin at different speeds](#zeta-adds-up-arrows-that-spin-at-different-speeds) | What is zeta, and what is a zero? |
| 2 | [The sum over all whole numbers equals a product over the primes](#the-sum-over-all-whole-numbers-equals-a-product-over-the-primes) | What does zeta have to do with the primes? |
| 3 | [A zero of zeta is not where a factor equals zero](#a-zero-of-zeta-is-not-where-a-factor-equals-zero) | If the product is never zero, where are the zeros? |
| 4 | [Each zero adds one wave to a smooth curve](#each-zero-adds-one-wave-to-a-smooth-curve) | What do the zeros do to the count of primes? |
| 5 | [Zeros appear because they are where the prime-encoding function blows up](#zeros-appear-because-they-are-where-the-prime-encoding-function-blows-up) | Why do the zeros show up in that formula? |
| 6 | [Zeros on the line Re = 1/2 keep every wave small](#zeros-on-the-line-re--12-keep-every-wave-small) | Why does it matter where the zeros are? |
| 7 | [Where the video simplifies](#where-the-video-simplifies) | What did the video gloss over? |

---

## Zeta adds up arrows that spin at different speeds

$$\zeta(s) = 1 + \frac{1}{2^s} + \frac{1}{3^s} + \frac{1}{4^s} + \frac{1}{5^s} + \cdots$$

Write $s = a + bi$. Each term is an arrow:

$$n^{-s} = n^{-a} \cdot e^{-ib\ln n}$$

- The **real part $a$** sets the arrow's length.
- The **imaginary part $b$** sets how far it turns.

With $b = 0$ every arrow points the same way. Give $s$ an imaginary part and every arrow rotates, each at its own speed (3 turns faster than 2, 4 faster than 3), so the chain curls up. The end of the chain is $\zeta(s)$. A **zero** is a value of $s$ where the chain lands back where it started.

> **The one rule to carry forward:** $x^{a+bi} = x^a \cdot e^{ib\ln x}$. Real part: how big. Imaginary part: how much it rotates. The same rule explains the arrows here and the waves in section 4.

---

## The sum over all whole numbers equals a product over the primes

This step, at 3:36 in the video, is the **Euler product**. It is the bridge between zeta and the primes.

$$1 + \frac{1}{2^s} + \frac{1}{3^s} + \frac{1}{4^s} + \cdots = \left(1 + \frac{1}{2^s} + \frac{1}{4^s} + \frac{1}{8^s} + \cdots\right)\left(1 + \frac{1}{3^s} + \frac{1}{9^s} + \cdots\right)\left(1 + \frac{1}{5^s} + \frac{1}{25^s} + \cdots\right)\cdots$$

Each factor uses the powers of one prime. Multiplying the product out means choosing one piece from every factor and multiplying the choices.

**Example: 18 = 2 × 3²**

| Factor for | Piece chosen |
|---|---|
| 2 | $1/2^s$ |
| 3 | $1/9^s$ |
| 5, 7, 11, … | $1$ |

Since $(1/a)^s \times (1/b)^s = 1/(ab)^s$, the choices multiply to $1/18^s$.

### Why every term appears exactly once

Every whole number factors into primes in exactly one way (the **Fundamental Theorem of Arithmetic**).

- **Every $n$ appears:** factor $n$ and pick the matching prime power from each factor.
- **Nothing appears twice:** a second way to make $1/n^s$ would be a second factorization of $n$, and there is none.

### Compact form

Each factor is a geometric series with ratio $1/p^s$, so

$$\zeta(s) = \prod_{p \text{ prime}} \frac{1}{1 - p^{-s}}$$

This holds only when the real part of $s$ is greater than 1. Elsewhere neither the sum nor the product converges.

**Bonus:** as $s \to 1$ the sum becomes $1 + \tfrac12 + \tfrac13 + \cdots$, which grows without limit. A product with finitely many factors would stay finite, so there must be infinitely many primes.

---

## A zero of zeta is not where a factor equals zero

Now that zeta is a product, it is tempting to think a zero must satisfy $\frac{1}{1 - p^{-s}} = 0$ for some prime. It doesn't. Where the Euler product works, it can never equal zero:

- **No single factor can be zero.** $\frac{1}{1-p^{-s}}$ is 1 divided by something, and that is never 0. The most a factor can do is blow up.
- **Where the product converges, it converges nicely.** For $\text{Re}(s) > 1$ the factors close in on 1 fast enough for absolute convergence, and an absolutely convergent product of nonzero factors is never zero. $\zeta$ is also nonzero on $\text{Re}(s) = 1$; that is harder to prove and is the key step in the Prime Number Theorem.

### So where do the zeros live?

The zeros that matter, called the **nontrivial zeros**, all sit in the strip $0 < \text{Re}(s) < 1$, where neither the sum nor the product converges. There $\zeta$ is defined by **analytic continuation**. (Zeta also has "trivial" zeros at $-2, -4, -6, \ldots$ They are easy to locate and only produce a small correction term in section 4. The subsection at the end of this section works out why $-2$ is one.)

**The same trick with a geometric series:**

$$1 + x + x^2 + x^3 + \cdots = \frac{1}{1-x}$$

The left side only makes sense for $|x| < 1$. The right side works everywhere except $x = 1$. At $x = 2$ the series runs off to infinity, yet $\frac{1}{1-x}$ calmly gives $-1$. The formula carries the function past where the series converges.

For zeta, one standard way uses the alternating series, which converges for $\text{Re}(s) > 0$:

$$\eta(s) = 1 - \frac{1}{2^s} + \frac{1}{3^s} - \frac{1}{4^s} + \cdots \qquad \zeta(s) = \frac{\eta(s)}{1 - 2^{1-s}}$$

A nontrivial zero is a point in the strip where $\eta(s) = 0$. Plug in $s = \tfrac12 + 14.1347i$ and the alternating sum heads toward 0. That is the first zero.

### Why −2 is a trivial zero

Plugging $s = -2$ into the original sum does not work: it gives $1 + 4 + 9 + 16 + \cdots$, which runs off to infinity. The sum only defines zeta for $\text{Re}(s) > 1$, so $\zeta(-2)$ means the value of the continued function.

**The standard argument.** The continued zeta satisfies a **functional equation** that relates its value at $s$ to its value at $1 - s$:

$$\zeta(s) = 2^s \, \pi^{s-1} \, \sin\!\left(\frac{\pi s}{2}\right) \Gamma(1-s)\, \zeta(1-s)$$

At $s = -2$:

$$\zeta(-2) = \underbrace{2^{-2}}_{1/4} \cdot \underbrace{\pi^{-3}}_{\text{finite}} \cdot \underbrace{\sin(-\pi)}_{0} \cdot \underbrace{\Gamma(3)}_{2} \cdot \underbrace{\zeta(3)}_{\approx 1.202} = 0$$

Every other factor is finite, so the sine forces the product to zero. The same happens at $-4, -6, \ldots$, since $\sin(\pi s/2)$ vanishes at every even integer.

The sine is also zero at $s = 0$ and $s = 2$, but there another factor blows up and cancels it:

| $s$ | $\sin(\pi s/2)$ | What the other factors do | $\zeta(s)$ |
|---|---|---|---|
| $-2$ | 0 | $\Gamma(3) = 2$ and $\zeta(3)$ are finite | 0 |
| $0$ | 0 | $\zeta(1)$ is the pole, which cancels the zero | $-\tfrac12$ |
| $2$ | 0 | $\Gamma(-1)$ is a pole, which cancels the zero | $\pi^2/6$ |

**A hands-on check with $\eta$.** At $s = -2$ the alternating series is

$$\eta(-2) = 1 - 4 + 9 - 16 + 25 - \cdots$$

This also diverges, so use the geometric-series trick from above: insert powers of $x$, sum where the series converges, then let the formula carry you to $x = 1$.

1. Start from $\sum y^n = \frac{1}{1-y}$.
2. Apply $y \frac{d}{dy}$ once: $\sum n\,y^n = \frac{y}{(1-y)^2}$.
3. Apply it again: $\sum n^2 y^n = \frac{y(1+y)}{(1-y)^3}$.
4. Set $y = -x$ and flip the sign:

$$x - 4x^2 + 9x^3 - 16x^4 + \cdots = \frac{x(1-x)}{(1+x)^3}$$

At $x = 1$ the factor $(1 - x)$ makes the right side 0, so $\eta(-2) = 0$ and

$$\zeta(-2) = \frac{0}{1 - 2^{3}} = \frac{0}{-7} = 0$$

Sanity check: step 2 at $s = -1$ gives $\frac{x}{(1+x)^2} \to \tfrac14$, so $\zeta(-1) = \frac{1/4}{1 - 4} = -\tfrac{1}{12}$, the known value. This route is a calculation rather than a proof: it relies on the fact that summing the $\eta$ series this way agrees with its analytic continuation.

**Why these zeros are called trivial.**

- **They are fully located.** One elementary factor puts them at exactly $-2, -4, -6, \ldots$
- **Their waves die out.** In the formula of section 4 each zero $\rho$ contributes $-x^\rho/\rho$, so the zero at $-2k$ contributes $x^{-2k}/(2k)$, which shrinks as $x$ grows. Summed over all $k$, these give exactly the $-\tfrac12\ln(1 - 1/x^2)$ correction term.

---

## Each zero adds one wave to a smooth curve

Sections 2 and 3 gave two facts: zeta is built from the primes, and it has zeros in the strip. The **explicit formula** joins them. This section states the formula and shows what it does. Section 5 says where it comes from.

Picture the primes as a staircase: a curve that stays flat between primes and steps up at each one. The cleanest staircase is $\psi(x)$. It steps up by $\ln p$ at every prime $p$ and at every prime power (4, 8, 9, 25, …). Those $\ln p$ weights make the formula exact. Riemann found it and von Mangoldt proved it:

$$\psi(x) = x - \sum_{\rho} \frac{x^\rho}{\rho} - \ln(2\pi) - \tfrac12 \ln\!\left(1 - \frac{1}{x^2}\right)$$

- $x$ is the smooth curve.
- The sum runs over every nontrivial zero $\rho$; **each zero gives one term, and that term is a wave.**
- The last two pieces are small corrections. (The final one is what the trivial zeros contribute.)

This is an exact equality, not an approximation.

### Why each term is a wave

Write a zero as $\rho = \beta + i\gamma$. The first one is $\tfrac12 + 14.13i$. By the rule from section 1:

$$x^\rho = x^\beta \cdot e^{i\gamma \ln x}$$

- **$\gamma$, the imaginary part,** spins $e^{i\gamma\ln x}$ around a circle as $x$ grows. That is the oscillation, and $\gamma$ sets its speed.
- **$\beta$, the real part,** sets the size, $x^\beta$. That is the amplitude.

Zeros come in conjugate pairs $\beta \pm i\gamma$, so the imaginary parts cancel and each pair leaves a real cosine wave:

$$\frac{2x^\beta}{|\rho|}\cos(\gamma \ln x - \text{phase})$$

Low zeros make slow, large waves. Higher zeros wiggle faster and are smaller (you divide by $|\rho|$), so they supply the fine detail. It works like a Fourier series whose frequencies are the zeros.

**What the rebuild looks like (x from 2 to 30):**

| Zeros used | Result |
|---|---|
| 0 | Just the straight line $x$ |
| 3 | A wobbly ramp that roughly follows the steps |
| 100 | Sharp jumps at 2, 3, 4, 5, 7, 8, 9, 11, 13, 16, 17, 19, 23, 25, 27, 29 |

---

## Zeros appear because they are where the prime-encoding function blows up

The waves in section 4 are not added by choice. They fall out of the Euler product:

1. **Take the log of the product.** A product over primes becomes a sum over primes.
2. **Differentiate.**
   $$\frac{\zeta'(s)}{\zeta(s)} = -\sum_{n = p^k} \frac{\ln p}{n^s}$$
   The right side has one term, of weight $\ln p$, for every prime power. Those are exactly the steps of $\psi(x)$, so this function encodes the staircase.
3. **Notice where it blows up:** at the pole of $\zeta$ at $s = 1$, and at every zero $\rho$ (dividing by $\zeta = 0$).
4. **Recover $\psi(x)$ with Perron's formula and residues.** Each blow-up point $a$ contributes $x^a$: the pole gives $x$, the smooth curve, and each zero gives $-x^\rho/\rho$, a wave.

In complex analysis, a function's singular points control its large-scale behavior. $\zeta'/\zeta$ holds the primes, and its only singular points (apart from small trivial ones) are $s = 1$ and the zeros. So the staircase is the smooth curve plus one wave per zero, with nothing left over.

**How this fits with where the zeros live (section 3):** the Euler product supplies $\zeta'/\zeta$ for $\text{Re}(s) > 1$. The contour argument then shifts left into the continued region and picks up a term from each zero it passes. The product gives the link to primes; the continuation holds the zeros.

---

## Zeros on the line Re = 1/2 keep every wave small

If every zero has $\beta = \tfrac12$, every wave has size about $\sqrt{x}$. At $x = 1{,}000{,}000$ that is $\sqrt{x} = 1{,}000$, which is where the video's "within about a thousand" comes from. (The precise bound carries some extra log factors.)

A single zero with $\beta = 0.6$ would make a wave growing like $x^{0.6}$. That eventually outruns every $\sqrt{x}$ wave, and the staircase would drift farther from the curve than the hypothesis allows.

| $x$ | $x^{0.5}$ | $x^{0.6}$ | Ratio |
|---:|---:|---:|---:|
| $10^3$ | 32 | 63 | 2.0× |
| $10^6$ | 1,000 | 3,981 | 4.0× |
| $10^9$ | 31,623 | 251,189 | 7.9× |
| $10^{12}$ | 1,000,000 | 15.8 million | 15.8× |

The gap widens without limit: the ratio is $x^{0.1}$.

### What about a zero with $\beta$ below 1/2?

Zeta's functional equation makes the zeros symmetric across the line: if $\beta + i\gamma$ is a zero, so is $(1-\beta) + i\gamma$. A zero at $\beta = 0.4$ would bring a partner at $\beta = 0.6$, and the partner makes the oversized wave.

---

## Where the video simplifies

- **Convergence.** The sum and the Euler product only hold for $\text{Re}(s) > 1$. The zeros sit where both fail, so the bridge from zeros to the staircase needs the explicit formula, not just the product.
- **The spiral near 2:58.** The chain of arrows on the line $\text{Re}(s) = \tfrac12$ is a loose picture. The raw sum does not converge there, so its endpoint only reaches $\zeta(s)$ if computed with a continued version such as $\eta$.
- **"Within about a thousand."** $\sqrt{x}$ sets the scale, but the proven bound under the hypothesis is about $\sqrt{x}\,(\ln x)^2$.
- **Zeros below 1/2.** The "one zero off the line breaks the ceiling" argument needs the symmetry of the zeros, which the video leaves out.

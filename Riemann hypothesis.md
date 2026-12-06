# How the zeros of zeta rebuild the primes

The Riemann zeta function can be written as a product over the primes. Because of that, each of its zeros contributes one wave, and adding the waves to a smooth curve reproduces the prime staircase exactly.

Study notes on ["How Claude Solved the Riemann Hypothesis"](https://www.youtube.com/watch?v=a6JGJPRALl0) by Sohil Rathi, roughly 2:29 to 4:55.

**Contents**

| # | Section | Question it answers |
|---|---|---|
| 1 | [Zeta adds up arrows that spin at different speeds](#1-zeta-adds-up-arrows-that-spin-at-different-speeds) | What is zeta, and what is a zero? |
| 2 | [The sum over all whole numbers equals a product over the primes](#2-the-sum-over-all-whole-numbers-equals-a-product-over-the-primes) | What does zeta have to do with the primes? |
| 3 | [Analytic continuation extends zeta past where the sum converges](#3-analytic-continuation-extends-zeta-past-where-the-sum-converges) | How is zeta defined where the sum diverges? |
| 4 | [A zero of zeta is not where a factor equals zero](#4-a-zero-of-zeta-is-not-where-a-factor-equals-zero) | If the product is never zero, where are the zeros? |
| 5 | [The prime staircase is a straight line minus one wave per zero](#5-the-prime-staircase-is-a-straight-line-minus-one-wave-per-zero) | What do the zeros do to the count of primes? |
| 6 | [Zeros appear because they are where the prime-encoding function blows up](#6-zeros-appear-because-they-are-where-the-prime-encoding-function-blows-up) | Why do the zeros show up in that formula? |
| 7 | [Zeros on the line Re = 1/2 keep every wave small](#7-zeros-on-the-line-re--12-keep-every-wave-small) | Why does it matter where the zeros are? |
| 8 | [Where the video simplifies](#8-where-the-video-simplifies) | What did the video gloss over? |

---

## 1. Zeta adds up arrows that spin at different speeds

$$\zeta(s) = 1 + \frac{1}{2^s} + \frac{1}{3^s} + \frac{1}{4^s} + \frac{1}{5^s} + \cdots$$

Write $s = a + bi$. Each term is an arrow:

$$n^{-s} = n^{-a} \cdot e^{-ib\ln n}$$

- The **real part $a$** sets the arrow's length.
- The **imaginary part $b$** sets how far it turns.

With $b = 0$ every arrow points the same way. Give $s$ an imaginary part and every arrow rotates, each at its own speed (3 turns faster than 2, 4 faster than 3), so the chain curls up. The end of the chain is $\zeta(s)$. A **zero** is a value of $s$ where the chain lands back where it started.

The video shows this in two steps, and the two pictures draw different things.

**Step 1: one value of $s$ gives one chain.**

![Frame from the video at 3:01: the input s in the complex plane and the chain of arrows ending at zeta(s)](riemann-zeta-arrows-video.png)

*Frame from the video at 3:01 (Sohil Rathi).*

- **Lower left, the input:** the point $s$ in the complex plane. The yellow segment is its real part $a$ and the short purple segment is its imaginary part $b$.
- **Center, the output:** the arrows $1/1^s, 1/2^s, 1/3^s, \ldots$ placed tip to tail. The first arrow always runs from 0 to 1. Because $b$ is not zero, each later arrow is turned a little more than the one before, so the chain curls into a spiral.
- **Cyan dot:** where the chain ends up, which is the value $\zeta(s)$ for this one $s$.

**Step 2: move $s$ and follow only the cyan dot.**

![Frame from the video at 3:20: s climbs the line Re = 1/2 while the path of zeta(s) passes through 0 again and again](riemann-zeta-path-through-zero-video.png)

*Frame from the video at 3:20 (Sohil Rathi).*

- **Left, the input:** $s$ now climbs the dashed line where the real part is $\tfrac12$.
- **Right, the output:** the chain is no longer drawn. Only its endpoint, the cyan dot, is kept, and the cyan curve is the trail it leaves as $s$ climbs. The bright loop is the most recent stretch.
- **Each pass through 0 is a zero.** Every time the trail goes through the point marked 0, the chain for that $s$ has landed back where it started, and the height of $s$ at that moment gets a pink dot. The four dots here are the first four zeros, at heights 14.13, 21.02, 25.01 and 30.42.

The white chain and the cyan curve are not the same path. Each point on the cyan curve is the end of a different chain, one for each height of $s$. Every chain starts by going from 0 to 1, but the curve only records where the chains end, so it has no reason to pass through 1.

**Step 3: the chain itself at a zero.** (Drawn for these notes; the video does not show this.)

![The chain of arrows for an s that is not a zero and for the first zero: both wind outward around zeta(s)](riemann-chain-at-zero.png)

Each panel draws the first 150 arrows for one $s$ on the line with real part $\tfrac12$. The color runs from dark blue for arrow 1 to light blue for arrow 150, so the order of the arrows can be followed outward.

- **The chain does not stop.** A chain that curls inward and comes to rest, as in step 1, needs the real part of $s$ to be greater than 1, and no zero lives there. On this line the arrows shrink too slowly (arrow $n$ has length $1/\sqrt{n}$). After a few jagged steps the chain winds outward in an ever-wider spiral.
- **The spiral has a fixed center, and the center is $\zeta(s)$.** This is the continued zeta of section 3. Precisely, for real part greater than 0,
  $$\zeta(s) = \lim_{N \to \infty}\left(\sum_{n=1}^{N} \frac{1}{n^s} - \frac{N^{1-s}}{1-s}\right)$$
  The subtracted term is the circling motion, with radius $\sqrt{N}/|1-s|$. What is left over is the center.
- **Left, not a zero:** $s = \tfrac12 + 10i$. The chain circles the point $1.54 - 0.12i$, away from its start.
- **Right, the first zero:** $s = \tfrac12 + 14.1347i$. The chain circles the point 0, which is its own starting point.

So "the chain lands back where it started" is shorthand. At a zero the chain never comes to rest at 0. The point it winds around is 0.

**Why the tip moves away from 0 in the right panel, even though $\zeta(s) = 0$.** The tip of the chain is the partial sum $1 + 1/2^s + \cdots + 1/N^s$, not $\zeta(s)$. On this line the sum diverges, so the tip never settles anywhere, at a zero or otherwise.

- **Where the widening loops come from.** Arrow $n$ has length $1/\sqrt{n}$ and is turned by only about $14.13/n$ from the arrow before it. Many short arrows, each turned slightly, trace an arc of a circle whose radius is length divided by turn, $\sqrt{n}/14.13$. That radius grows with $n$.
- **The partial sum is a fixed part plus a circling part.**
  $$\sum_{n=1}^{N} \frac{1}{n^s} \;\approx\; \underbrace{\zeta(s)}_{\text{fixed center}} \;+\; \underbrace{\frac{N^{1-s}}{1-s}}_{\text{circling, radius } \sqrt{N}/|1-s|}$$
  At the first zero the fixed part is 0, so the tip is the circling part alone. It loops around 0 at a distance of about $\sqrt{N}/14.1$.

| Arrows $N$ | Distance of the tip from 0 | After subtracting the circling part |
|---:|---:|---:|
| 10 | 0.247 | 0.161 |
| 150 | 0.868 | 0.041 |
| 1,000 | 2.236 | 0.016 |
| 10,000 | 7.071 | 0.005 |
| 100,000 | 22.358 | 0.002 |

The middle column grows without limit. The last column goes to 0, and that limit is what "$\zeta(s) = 0$" means. In the left panel the same subtraction leaves $1.54 - 0.12i$.

Section 3 shows the same structure with a geometric series. At $x = 2$ the partial sums of $1 + x + x^2 + \cdots$ are $1, 3, 7, 15, \ldots$, which equal $-1 + 2^{N+1}$: a fixed part, $-1$, plus a runaway part. The continued value $\frac{1}{1-x} = -1$ is the fixed part, and the partial sums never approach it. The zeta chain behaves the same way, except that its runaway part circles instead of heading off in one direction.

> **The one rule to carry forward:** $x^{a+bi} = x^a \cdot e^{ib\ln x}$. Real part: how big. Imaginary part: how much it rotates. The same rule explains the arrows here and the waves in section 5.

---

## 2. The sum over all whole numbers equals a product over the primes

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

## 3. Analytic continuation extends zeta past where the sum converges

The sum and the product only define zeta for $\text{Re}(s) > 1$. Every zero lies outside that region, so zeta has to be extended before zeros can be discussed at all. The extension is called **analytic continuation**.

**The idea, with a geometric series:**

$$1 + x + x^2 + x^3 + \cdots = \frac{1}{1-x}$$

The left side only makes sense for $|x| < 1$. The right side works everywhere except $x = 1$. At $x = 2$ the series runs off to infinity, yet $\frac{1}{1-x}$ calmly gives $-1$. The formula carries the function past where the series converges.

**The extension is not a choice.** An analytic function (one with a complex derivative wherever it is defined) is pinned down everywhere by its values on any small region. So there is at most one extended function, and $\zeta(s)$ has a definite value even where the sum diverges.

**One function, many formulas.** What is unique is the function, not the way of writing it. The same function can have several formulas, each valid on its own region, and wherever two of them apply they must give the same number. The geometric example already has a second formula: for $|x| > 1$,

$$\frac{1}{1-x} = -\frac{1}{x} - \frac{1}{x^2} - \frac{1}{x^3} - \cdots$$

At $x = 2$ this gives $-\left(\tfrac12 + \tfrac14 + \tfrac18 + \cdots\right) = -1$, the same value as before. The series in powers of $x$ and the series in powers of $1/x$ are two descriptions of one function, each usable on a different region.

### Two formulas compute that one extension, each on its own region

**The alternating series reaches $\text{Re}(s) > 0$.** Subtracting twice the even terms from the sum flips their signs, and the even terms add up to $2^{-s}\zeta(s)$:

$$\eta(s) = 1 - \frac{1}{2^s} + \frac{1}{3^s} - \frac{1}{4^s} + \cdots = \left(1 - 2^{1-s}\right)\zeta(s) \qquad\Longrightarrow\qquad \zeta(s) = \frac{\eta(s)}{1 - 2^{1-s}}$$

The alternating signs make $\eta$ converge for $\text{Re}(s) > 0$, so the right side defines zeta there.

**The functional equation reaches the rest.** It relates the value at $s$ to the value at $1 - s$:

$$\zeta(s) = 2^s \, \pi^{s-1} \, \sin\!\left(\frac{\pi s}{2}\right) \Gamma(1-s)\, \zeta(1-s)$$

If $\text{Re}(s) < 0$ then $\text{Re}(1 - s) > 1$, so the $\zeta(1-s)$ on the right is given by the original sum.

| Region | How zeta is computed there |
|---|---|
| $\text{Re}(s) > 1$ | The original sum, or the Euler product |
| $0 < \text{Re}(s) \le 1$ | $\eta(s) / (1 - 2^{1-s})$ |
| $\text{Re}(s) \le 0$ | The functional equation, from $\zeta(1-s)$ |

These are not two competing extensions. The table lists three ways of computing the same function, and where two of them apply they agree. For example, $s = \tfrac14$ lies in the strip, so both continuation formulas work there:

| Route to $\zeta(\tfrac14)$ | Calculation | Result |
|---|---|---:|
| Alternating series | $\eta(\tfrac14) / (1 - 2^{3/4}) = 0.554487 / (-0.681793)$ | $-0.813278$ |
| Functional equation | $2^{1/4}\,\pi^{-3/4}\,\sin(\tfrac{\pi}{8})\,\Gamma(\tfrac34)\,\zeta(\tfrac34)$, with $\zeta(\tfrac34) = -3.441285$ | $-0.813278$ |

The extended function is finite everywhere except $s = 1$, where it has a pole. That pole is the harmonic series from the bonus in section 2.

---

## 4. A zero of zeta is not where a factor equals zero

Since zeta is a product over the primes, it is tempting to think a zero must satisfy $\frac{1}{1 - p^{-s}} = 0$ for some prime. It doesn't. Where the Euler product works, it can never equal zero:

- **No single factor can be zero.** $\frac{1}{1-p^{-s}}$ is 1 divided by something, and that is never 0. The most a factor can do is blow up.
- **Where the product converges, it converges nicely.** For $\text{Re}(s) > 1$ the factors close in on 1 fast enough for absolute convergence, and an absolutely convergent product of nonzero factors is never zero. $\zeta$ is also nonzero on $\text{Re}(s) = 1$; that is harder to prove and is the key step in the Prime Number Theorem.

### So where do the zeros live?

Only in the continued region from section 3, $\text{Re}(s) < 1$. They come in two kinds:

- **Nontrivial zeros** sit in the strip $0 < \text{Re}(s) < 1$. There $\zeta = \eta / (1 - 2^{1-s})$, so a nontrivial zero is a point in the strip where $\eta(s) = 0$. Plug in $s = \tfrac12 + 14.1347i$ and the alternating sum heads toward 0. That is the first zero. These are the zeros the Riemann hypothesis is about.
- **Trivial zeros** sit at $-2, -4, -6, \ldots$ They are easy to locate and only produce a small correction term in section 5. The subsection below works out why $-2$ is one.

### Why −2 is a trivial zero

Plugging $s = -2$ into the original sum does not work: it gives $1 + 4 + 9 + 16 + \cdots$, which runs off to infinity. The sum only defines zeta for $\text{Re}(s) > 1$, so $\zeta(-2)$ means the value of the continued function from section 3.

**The standard argument.** Plug $s = -2$ into the functional equation from section 3:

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

This also diverges, so use the geometric-series trick from section 3: insert powers of $x$, sum where the series converges, then let the formula carry you to $x = 1$.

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
- **Their waves die out.** In the formula of section 5 each zero $\rho$ contributes $-x^\rho/\rho$, so the zero at $-2k$ contributes $x^{-2k}/(2k)$, which shrinks as $x$ grows. Summed over all $k$, these give exactly the $-\tfrac12\ln(1 - 1/x^2)$ correction term.

---

## 5. The prime staircase is a straight line minus one wave per zero

Sections 2 and 4 gave two facts: zeta is built from the primes, and it has zeros in the strip. The **explicit formula** joins them. This section states the formula and shows what it does. Section 6 says where it comes from.

### The staircase ψ(x) counts primes with weight ln p

**Start with plain counting.** Walk along the number line and keep a running count of the primes you have passed. The count stays flat between primes and jumps by 1 at each prime, so its graph is a staircase. It is written $\pi(x)$. For example $\pi(10) = 4$, counting 2, 3, 5, 7.

**Now change the height of the steps.** $\psi(x)$ is the same walk with two changes:

- At a prime $p$ the step has height $\ln p$ instead of 1.
- There is also a step of height $\ln p$ at each power of $p$ ($p^2, p^3, \ldots$).

**Worked out up to 10:**

| $n$ | Why it steps | Step height | $\psi$ so far |
|---:|---|---:|---:|
| 2 | prime | $\ln 2 = 0.693$ | 0.693 |
| 3 | prime | $\ln 3 = 1.099$ | 1.792 |
| 4 | $2^2$ | $\ln 2 = 0.693$ | 2.485 |
| 5 | prime | $\ln 5 = 1.609$ | 4.094 |
| 6 | no step | 0 | 4.094 |
| 7 | prime | $\ln 7 = 1.946$ | 6.040 |
| 8 | $2^3$ | $\ln 2 = 0.693$ | 6.733 |
| 9 | $3^2$ | $\ln 3 = 1.099$ | 7.832 |
| 10 | no step | 0 | 7.832 |

So $\psi(10) = 7.832$. Numbers like 6 and 10 give no step because they mix two different primes.

**Why bother with the weights?**

- **They straighten the staircase.** Primes thin out: near a large number $x$, roughly one number in $\ln x$ is prime. A step of height $\ln p$ makes up for that thinning, so $\psi(x)$ climbs at an average slope of 1 and follows the straight line $y = x$: $\psi(10) = 7.83$, $\psi(100) = 94.05$, $\psi(1000) = 996.68$. The plain count $\pi(x)$ follows a curve instead.
- **They are what zeta hands over.** The $\ln p$ weights and the prime-power steps fall out of the Euler product on their own (section 6). With them the formula below is exact; for $\pi(x)$ it is messier.

Nothing is lost by switching: the steps of $\psi$ still show where every prime is.

**The staircase up to 30:**

![The staircase psi(x) for x up to 30, with the line y = x](riemann-psi-staircase.png)

- **The tick marks are the steps.** There are 16 of them up to 30: the ten primes, and the prime powers 4, 8, 9, 16, 25, 27 (written as $2^2$, $2^3$, $3^2$, $2^4$, $5^2$, $3^3$).
- **Step heights differ.** A prime $p$ gives a step of $\ln p$, so the steps get taller as the primes get larger: $\ln 2 = 0.69$ at 2, but $\ln 23 = 3.14$ at 23. A prime power gives only the small step of its base prime, such as $\ln 2$ at 16.
- **The staircase climbs at the same slope as the dashed line $y = x$, a little below it.** Taller steps make up for longer flat stretches. It ends at $\psi(30) = 28.48$.
- **The orange line is $y = x$ with the correction terms.** It is $x - \ln(2\pi) - \tfrac12\ln(1 - 1/x^2)$, the explicit formula below with the sum over zeros left out. The first correction lowers the line by a constant $\ln(2\pi) = 1.84$. The second is tiny: it raises the line by 0.14 at $x = 2$ and by 0.0006 at $x = 30$. This line runs through the middle of the steps.

The gap between the staircase and the orange line is what the zeros account for.

### The explicit formula

Riemann found it and von Mangoldt proved it:

$$\psi(x) = x - \sum_{\rho} \frac{x^\rho}{\rho} - \ln(2\pi) - \tfrac12 \ln\!\left(1 - \frac{1}{x^2}\right)$$

- $x$ is the straight line $y = x$, the smooth trend that $\psi$ follows.
- The sum runs over every nontrivial zero $\rho$; **each zero gives one term, and that term is a wave.**
- The last two pieces are small corrections. (The final one is what the trivial zeros contribute.)

This is an exact equality, not an approximation.

### Why each term is a wave

Write a zero as $\rho = \beta + i\gamma$. The first one is $\tfrac12 + 14.13i$. By the rule from section 1:

$$x^\rho = x^\beta \cdot e^{i\gamma \ln x}$$

- **$\gamma$, the imaginary part,** spins $e^{i\gamma\ln x}$ around a circle as $x$ grows. That is the oscillation, and $\gamma$ sets its speed.
- **$\beta$, the real part,** sets the size, $x^\beta$. That is the amplitude.

**Zeros come in conjugate pairs.** Whenever $\beta + i\gamma$ is a zero, its mirror image $\beta - i\gamma$ is a zero too. The reason is that zeta is built from real ingredients, so mirroring the input mirrors the output:

$$\zeta(\bar{s}) = \overline{\zeta(s)}$$

In the arrow picture of section 1, replacing $s = a + bi$ with $\bar{s} = a - bi$ keeps every arrow's length $n^{-a}$ and reverses its rotation. The whole chain is reflected across the horizontal axis, and so is its endpoint. If the chain ends at 0, the reflected chain ends at 0 too. The same holds in the strip, where zeta is $\eta(s)/(1 - 2^{1-s})$ and both pieces again have real coefficients.

**Each pair adds up to a real wave.** $\psi(x)$ is a real number, but a single term $x^\rho/\rho$ is complex. The pairing is what cancels the imaginary parts. Write $\rho = |\rho|\,e^{i\varphi}$. Then

$$\frac{x^\rho}{\rho} = \frac{x^\beta}{|\rho|}\, e^{i(\gamma \ln x - \varphi)}$$

and the partner $\bar\rho$ gives the complex conjugate of this. A number plus its conjugate is twice its real part:

$$\frac{x^\rho}{\rho} + \frac{x^{\bar\rho}}{\bar\rho} = \frac{2x^\beta}{|\rho|}\cos(\gamma \ln x - \varphi)$$

**The first pair, drawn.** For $\rho = \tfrac12 + 14.1347i$ the numbers are $|\rho| = 14.14$ and $\varphi = 1.535$ radians, so the wave is

$$\frac{2\sqrt{x}}{14.14}\cos(14.13 \ln x - 1.535)$$

![The first zero: the spiral traced by the arrow, and the wave it produces](riemann-first-zero-wave.png)

- **Left:** the complex number $x^\rho/\rho$ is an arrow from the origin. As $x$ grows the arrow gets longer (length $\sqrt{x}/14.14$) and turns (angle $14.13\ln x - 1.535$), so its tip traces a spiral.
- **Right:** the wave is twice the arrow's horizontal position. Each time the arrow goes around once, the wave completes one cycle.

| $x$ | Arrow tip (real, imaginary) | Wave height |
|---:|---|---:|
| 10 | $(0.206,\ -0.088)$ | $0.411$ |
| 20 | $(-0.316,\ 0.010)$ | $-0.632$ |
| 40 | $(0.422,\ 0.149)$ | $0.843$ |

Two things to notice in the right panel:

- **The wave grows.** Its size is $2\sqrt{x}/14.14$, the dashed curve.
- **The wave stretches.** The angle depends on $\ln x$, so one full turn takes a fixed ratio of $x$, a factor of $e^{2\pi/14.13} \approx 1.56$. The crests get farther apart as $x$ grows.

The explicit formula subtracts this wave from the straight line, then does the same for every other pair.

Low zeros make slow, large waves. Higher zeros wiggle faster and are smaller (you divide by $|\rho|$), so they supply the fine detail. It works like a Fourier series whose frequencies are the zeros.

### The waves rebuild the staircase

Each line is the explicit formula with the sum cut off after a number of pairs of zeros. The orange line uses no zeros. The blue lines use 1, 10 and 100 pairs, darker for more zeros. The true staircase is the wide gray track underneath.

![The staircase psi(x) rebuilt from the explicit formula using 0, 1, 10 and 100 pairs of zeros](riemann-psi-rebuild.png)

| Pairs of zeros used | Line color | What the formula gives (x up to 10) |
|---:|---|---|
| 0 | orange | The straight line with the correction terms, the same orange line as in the staircase figure above. It cuts through the middle of the steps. |
| 1 | light blue | The line with one wave subtracted, the wave drawn above for the first zero. It already flattens near the long flat stretch from 5 to 7. |
| 10 | medium blue | A wobbly staircase. The tall steps at 3, 5 and 7 are clear, and the small ones at 4 and 8 are starting to show. |
| 100 | dark blue | Sharp jumps at all 7 places: 2, 3, 4, 5, 7, 8, 9. The same holds further out, at 11, 13, 16, 17, 19, 23, 25, 27, 29. |

Two things to notice:

- **No wave knows where a prime is.** Each one is a smooth cosine in $\ln x$. The steps appear only where many waves line up and reinforce each other, and the flat stretches are where they cancel.
- **The ripples next to each jump are from cutting the sum off.** They narrow as more zeros are added. With every zero included the formula matches the staircase exactly, passing through the midpoint of each jump.

---

## 6. Zeros appear because they are where the prime-encoding function blows up

The waves in section 5 are not added by choice. They fall out of the Euler product:

1. **Take the log of the product.** A product over primes becomes a sum over primes.
2. **Differentiate.**
   $$\frac{\zeta'(s)}{\zeta(s)} = -\sum_{n = p^k} \frac{\ln p}{n^s}$$
   The right side has one term, of weight $\ln p$, for every prime power. Those are exactly the steps of $\psi(x)$, so this function encodes the staircase.
3. **Notice where it blows up:** at the pole of $\zeta$ at $s = 1$, and at every zero $\rho$ (dividing by $\zeta = 0$).
4. **Recover $\psi(x)$ with Perron's formula and residues.** Each blow-up point $a$ contributes $x^a$: the pole gives $x$, the smooth curve, and each zero gives $-x^\rho/\rho$, a wave.

In complex analysis, a function's singular points control its large-scale behavior. $\zeta'/\zeta$ holds the primes, and its only singular points (apart from small trivial ones) are $s = 1$ and the zeros. So the staircase is the smooth curve plus one wave per zero, with nothing left over.

**How this fits with continuation and where the zeros live (sections 3 and 4):** the Euler product supplies $\zeta'/\zeta$ for $\text{Re}(s) > 1$. The contour argument then shifts left into the continued region and picks up a term from each zero it passes. The product gives the link to primes; the continuation holds the zeros.

---

## 7. Zeros on the line Re = 1/2 keep every wave small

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

Combined with the conjugate pairs of section 5, a zero off the line would come in a set of four, $\beta \pm i\gamma$ and $(1-\beta) \pm i\gamma$, while a zero on the line comes in a pair, $\tfrac12 \pm i\gamma$.

---

## 8. Where the video simplifies

- **Convergence.** The sum and the Euler product only hold for $\text{Re}(s) > 1$. The zeros sit where both fail, so the bridge from zeros to the staircase needs the explicit formula, not just the product.
- **The spiral near 2:58.** The chain of arrows on the line $\text{Re}(s) = \tfrac12$ is a loose picture. The raw sum does not converge there, so its endpoint only reaches $\zeta(s)$ if computed with a continued version such as $\eta$. Step 3 of section 1 draws what the raw chain does instead.
- **"Within about a thousand."** $\sqrt{x}$ sets the scale, but the proven bound under the hypothesis is about $\sqrt{x}\,(\ln x)^2$.
- **Zeros below 1/2.** The "one zero off the line breaks the ceiling" argument needs the symmetry of the zeros, which the video leaves out.

# On two conjectures of Pomerance and Sárközy

**Yuchen Ding and Honghu Liu** · [Read the paper (PDF)](Ding-Liu-Sarkozy28-29.pdf)

We prove two [conjectures of Pomerance and Sárközy (1988)](https://math.dartmouth.edu/~carlp/PDF/66.pdf#page=3), listed as Conjectures 28 and 29 in [Sárközy’s 2001 problem list](https://doi.org/10.1023/A:1015236305093).

For $A\subseteq\{1,\ldots,N\}$, write $H(A)=\sum_{a\in A}1/a$.

- **Conjecture 28.** Let $Q(N;k)$ be the maximum of $H(A)$ over sets containing no pair $a<b$ with $a\mid b$ and $b/a\equiv1\pmod{k}$.
- **Conjecture 29.** Let $P(N;k,r)$ be the maximum of $H(A)$ over primitive sets in the residue class $r\bmod k$. A set is primitive if no two distinct elements divide one another.

## Main results

Write $c(k)=\sqrt{2\varphi(k)/(\pi(\varphi(k)+3))}$. For each fixed $k\ge1$ and every integer $r$, as $N\to\infty$,

$$
\begin{aligned}
Q(N;k)&\sim c(k)\frac{\log N}{\sqrt{\log\log N}},\\
P(N;k,r)&\sim c\!\left(\frac{k}{\gcd(k,r)}\right)
\frac{\log N}{k\sqrt{\log\log N}}.
\end{aligned}
$$

Both conjectures have the **best possible absolute constant** $\sqrt{2/\pi}$. The asymptotic formulas remain valid uniformly for $\varphi(k)=o(\log\log N)$.

The key observation is that two primes in mutually inverse residue classes have product congruent to $1$ modulo $k$. Counting these products together with primes congruent to $1$ gives the sharp upper bounds.

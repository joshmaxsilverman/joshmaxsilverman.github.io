---
layout: post
published: true
title: Can you “Scorigami”?
date: 2026/12/04
subtitle: How many ways can you reach the target score in a version of football where everyone gets CTE during the game?
tags: counting
source: fiddler
kind: puzzle
theme: combinatorics
hide_from_recent: true
---

> **Question**: The website “[NFL Scorigami](https://nflscorigami.com/)” tracks all the scores of all the NFL (i.e., professional American football) games. Every so often, there’s a novel final score that has never been achieved before. Such results are declared “Scorigami!,” a portmanteau of “score” and “origami.”
>
> Per the Scorigami site, the most common final score of a game is 20-17. Of course, there are many ways to achieve scores like these in a game, as teams can score 2 points (via a safety), 3 points (via a field goal), 6 points (via a touchdown), 7 points (via a touchdown and a subsequent extra point), or 8 points (via a touchdown and a subsequent two-point conversion) at a time.
>
> Assume a team scores 20 points via some combination of 2-, 3-, 6-, 7-, and 8-point scoring events. For example, one such combination is scoring two 7-pointers and one 6-pointer. Note that the order of the events doesn’t matter here, so scoring the 6-pointer first isn’t a considered distinct combination from scoring a 7-pointer first.
>
> How many different combinations are there that result in 20 points?
>
> **Extra Credit**: Suppose there’s a variant of football in which the games are very, very long and the point totals are very, very large. In particular, a typical team score is some large number $N$, where points can still be scored via 2-, 3-, 6-, 7-, and 8-point scoring events.
>
> As $N$ gets very large, the number of combinations that result in $N$ points winds up being proportional to $N^4$, and can be written as $A\cdot N^4$, where $A$ is some constant.
>
> What is the value of $A$?

<!--more-->

([Fiddler on the Proof](https://thefiddler.substack.com/p/can-you-scorigami))

## Solution

for the first part, we can represent the number of 2s, 3s, ... used by polynomials.
for e.g. $7$, zero used 7s corresponds to 1, one used 7 corresponds to $x^7$, two used 7s corresponds to $x^{14}$, and so on.
were $N$ infinite then the legitimate choices for $7$ would be represented by 

$$ 1 + x^7 + x^{14} + x^{21} + \ldots = \frac{1}{1-x^7}. $$

we can do the same for the other choices.
if we multiply them all together, then the coefficient on $x^N$ corresponds to the number of ways to form the number $N$ out of $2,3,6,7,$ and $8$.

so, we can just expand 

$$ \frac{1}{1-x^2}\frac{1}{1-x^3}\frac{1}{1-x^6}\frac{1}{1-x^7}\frac{1}{1-x^8}. $$

doing this expansion and taking the coefficient on $x^{20}$ gets $24$ ways to form the score of $20$.

```python
import sympy as sp
from sympy.polys.rings import ring
from sympy.polys.ring_series import rs_series_inversion

R, x = ring("x", sp.ZZ)
denom = (1 - x**2) * (1 - x**3) * (1 - x**6) * (1 - x**7) * (1 - x**8)
series = rs_series_inversion(denom, x, 21)

coeff = series.coeff(x**20)
```

### Extra credit

for the general question, i thought to manipulate the polynomials above, take residues, and so on before striking on a clean solution space approach.

what sub-volume of the solution space corresponds to valid deconstructions of $N$?

if a particular point $\left(N_2,N_3,N_6,N_7,N_8\right)$ is valid, then $2N_2 + 3N_3 + 6N_6 + 7N_7 + 8N_9 = N$.
approximating the discrete sum as a volume integral over solution space, we can integrate the $\delta$-distribution over all possible combos (there can be at most $N/2$ twos, $N/3$ threes, and so on...)

$$ \begin{align}
		\gamma_N \approx \int\limits_0^{\frac12N} &\text{d}N_2 \int\limits_0^{\frac13N} \text{d}N_3 \int\limits_0^{\frac16N} \text{d}N_6 \int\limits_0^{\frac17N} \text{d}N_7 \int\limits_0^{\frac18N} \text{d}N_8 \\ 
		&\delta\left(2N_2 + 3N_3 + 6N_6 + 7N_7 + 8N_8 - N\right). 
	\end{align}
$$

changing variables from the $N_j$ to the subtotals from each kind of number $S_j = j \cdot N_j$ we get 

$$ 
	\begin{align}
		\gamma_N \approx \int\limits_0^{N} &\frac{\text{d}S_2}{2} \int\limits_0^{N} \frac{\text{d}S_3}{3} \int\limits_0^{N} \frac{\text{d}S_6}{6} \int\limits_0^{N} \frac{\text{d}S_7}{7} \int\limits_0^{N} \frac{\text{d}S_8}{8} \\
		&\delta\left(S_2 + S_3 + S_6 + S_7 + S_8 - N\right). 
	\end{align}
$$

the $\delta$-distribution ensures that all these solutions add up to $N$ so $S_8$ has to make up whatever headspace is left over after picking $S_2, S_3, S_6,$ and $S_7$.
in other words, we have no choice for $S_8.$

$S_7$ can range from zero up to what's left over after picking $S_2, S_3,$ and $S_6$. 
the same logic applies to $S_2, S_3,$ and $S_6$ so

$$ 
	\gamma_N \approx \frac{1}{2\cdot3\cdot6\cdot7\cdot8}\int\limits_0^{N} \text{d}S_2 \int\limits_0^{N-S_2} \text{d}S_3 \int\limits_0^{N-S_2-S_3} \text{d}S_6 \int\limits_0^{N-S_2-S_3-S_6} \text{d}S_7. 
$$

the integral comes to $\frac1{4!} N^4$ so, the scaling coefficient $A$ is $\frac{1}{4!}\frac{1}{2\cdot 3\cdot 6\cdot 7\cdot 8}. $

plotting $\gamma_N/N^4$, the plot clearly asymptotes to $A.$

it is clear from inspection that there is a term proportional to $1/N$ on top of the asymptotic value in $\Gamma_N/N^4$.
this is a hint that we have neglected something one dimension less than the full solution space.
in fact, because we integrate starting from zero, any solution that's on the boundary of the space only gets half a unit of its little patch of space.

so how many solutions are there with a zeroed out variable?
if for instance we leave out $2$ then we have a similar condition for success $3N_3 + 6N_3 + 7N_7 + 8N_8 = N$ which is the same problem again, one dimension down. this contributes to the integral a term like 

$$ \frac12 \frac{1}{3!}\frac{1}{3\cdot 6\cdot 7\cdot 8}N^3 $$

the $\frac12$ is because we already counted half of the patch and the rest follows the logic from before.

so, taking the other zeroed out numbers into account, the second order correction is 

$$ \gamma_N \approx A N^4 + \overbrace{\frac12\frac{1}{3!}\left(\frac{1}{3\cdot 6\cdot 7\cdot 8} + \ldots + \frac{1}{2\cdot 3\cdot 6\cdot 7} \right)}^B N^3. $$

the second order correction is plotted in salmon on the plot, and accounts for almost all of the outstanding error.

![](/img/2026-12-04-fiddler-scorigami-asymptotics.png){:width="600 px" class="image-centered" caption="Normalized coefficients $\gamma_N / N^4$ from the expansion for $N$ (blue) converging to the horizontal asymptote $A = \frac{1\}{4!\cdot 2\cdot 3\cdot 6\cdot 7\cdot 8\} = \frac{1\}{48384\}$ (gold). The second order correction is also plotted (salmon) that takes into account the faces where each number is zeroed out."}

<br>

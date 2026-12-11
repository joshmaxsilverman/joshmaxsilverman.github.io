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

For the first part, we can use polynomials to represent the valid usage of the numbers $2$s, $3$s, ....
For example, zero used $7$s corresponds to $x^0$, one used $7$ corresponds to $x^7$, two used $7$s corresponds to $x^{14}$, and so on.
So, the legitimate choices for how many $7$s to use is represented by 

$$ 1 + x^7 + x^{14} + x^{21} + \ldots = \frac{1}{1-x^7}. $$

we can do the same for the other choices.
Then, if we multiply them together, the coefficient on $x^N$ corresponds to the number of valid ways to form the number $N$ out of $2,3,6,7,$ and $8$.

So, we can just expand 

$$ \frac{1}{1-x^2}\frac{1}{1-x^3}\frac{1}{1-x^6}\frac{1}{1-x^7}\frac{1}{1-x^8}. $$

Doing this and taking the coefficient on $x^{20}$ gets $24$ ways to form the score of $20$.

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

For the general question, I thought to manipulate the polynomials above, take residues, and so on before striking on a clean solution space approach.

What sub-volume of the solution space corresponds to valid deconstructions of $N$?

If a particular point $\left(N_2,N_3,N_6,N_7,N_8\right)$ is valid, then it will satisfy 

$$2N_2 + 3N_3 + 6N_6 + 7N_7 + 8N_8 = N$$

and the number of valid solutions is trivially (there can be at most $N/2$ twos, $N/3$ threes, and so on...)

$$ \sum_{N_2=0}^{\frac12N} \sum_{N_3=0}^{\frac13N} \sum_{N_6=0}^{\frac16N} \sum_{N_7=0}^{\frac17N} \sum_{N_8=0}^{\frac18N} \mathcal{I}(2N_2 + 3N_3 + 6N_6 + 7N_7 + 8N_8 = N), $$

where $\mathcal{I}$ is the indicator function.

We can approximate the discrete sum by a volume integral over solution space. 
Replacing the indicator function with the $\delta$-distribution over all possible combos

$$ \begin{align}
		\gamma_N \approx \int\limits_0^{\frac12N} &\text{d}N_2 \int\limits_0^{\frac13N} \text{d}N_3 \int\limits_0^{\frac16N} \text{d}N_6 \int\limits_0^{\frac17N} \text{d}N_7 \int\limits_0^{\frac18N} \text{d}N_8 \\ 
		&\delta\left(2N_2 + 3N_3 + 6N_6 + 7N_7 + 8N_8 - N\right). 
	\end{align}
$$

Changing variables from the $N_j$ to the subtotals from each kind of number $S_j = j \cdot N_j$, we get 

$$ 
	\begin{align}
		\gamma_N \approx \int\limits_0^{N} &\frac{\text{d}S_2}{2} \int\limits_0^{N} \frac{\text{d}S_3}{3} \int\limits_0^{N} \frac{\text{d}S_6}{6} \int\limits_0^{N} \frac{\text{d}S_7}{7} \int\limits_0^{N} \frac{\text{d}S_8}{8} \\
		&\delta\left(S_2 + S_3 + S_6 + S_7 + S_8 - N\right). 
	\end{align}
$$

The $\delta$-distribution ensures that all these solutions add up to $N$, so $S_8$ has to make up whatever headspace is left over after picking $S_2, S_3, S_6,$ and $S_7$.
In other words, we have no choice for $S_8.$

$S_7$ can range from zero up to what's left over after picking $S_2, S_3,$ and $S_6$. 
The same logic applies to $S_2, S_3,$ and $S_6$ so

$$ 
	\gamma_N \approx \frac{1}{2\cdot3\cdot6\cdot7\cdot8}\int\limits_0^{N} \text{d}S_2 \int\limits_0^{N-S_2} \text{d}S_3 \int\limits_0^{N-S_2-S_3} \text{d}S_6 \int\limits_0^{N-S_2-S_3-S_6} \text{d}S_7. 
$$

The integral comes to $\frac1{4!} N^4$ so, the scaling coefficient $A$ is $\frac{1}{4!}\frac{1}{2\cdot 3\cdot 6\cdot 7\cdot 8}. $

Plotting $\gamma_N/N^4$ (gold curve), it clearly asymptotes to $A$ as $N$ gets large.

![](/img/2026-12-04-fiddler-scorigami-asymptotics.png){:width="600 px" class="image-centered" caption="Normalized coefficients $\gamma_N / N^4$ from the expansion for $N$ (blue) converging to the horizontal asymptote $A = \frac{1\}{4!\cdot 2\cdot 3\cdot 6\cdot 7\cdot 8\} = \frac{1\}{48384\}$ (gold). The second order correction is also plotted (salmon) that takes into account the faces where each number is zeroed out."}

It is clear from inspection of the blue data points that there is a term proportional to $1/N$ on top of the asymptotic value in $\gamma_N/N^4$.
This is a hint that we've neglected something that's one dimension less than the full solution space.
In fact, because we integrate starting from zero, any solution that's on the boundary of the space only gets half of the little patch of space that it is due.

So how many solutions are there with a zeroed out variable?
If for instance we left out $2$ then we'd have a similar condition $3N_3 + 6N_3 + 7N_7 + 8N_8 = N$ which is the same problem again, one dimension down. 
This contributes to the integral a term like 

$$ \frac12 \frac{1}{3!}\frac{1}{3\cdot 6\cdot 7\cdot 8}N^3 $$

The $\frac12$ is because we already counted half of the patch and the integral follows the logic from before.

So, taking the other zeroed out numbers into account, the second order correction is 

$$ \gamma_N \approx A N^4 + \overbrace{\frac12\frac{1}{3!}\left(\frac{1}{3\cdot 6\cdot 7\cdot 8} + \frac{1}{2\cdot 3\cdot 7\cdot 8} + \ldots + \frac{1}{2\cdot 3\cdot 6\cdot 7} \right)}^B N^3. $$

The second order correction, plotted in salmon on the plot, accounts for almost all the outstanding error.


<br>

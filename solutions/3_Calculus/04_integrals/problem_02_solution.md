# Problem 2. Powers, Roots, and the Domain

## Question

Compute

$$
\int\left(2\sqrt{x}+\frac{3}{x^2}-x^{1/3}\right)\,dx.
$$

First rewrite the terms as powers, determine the domain of the original expression, and verify the result by differentiation.

> **Why this problem:** it reinforces the power rule and reminds the student to keep track of the domain.

## Solution

**Power form and domain.** Rewrite the integrand as

$$
2x^{1/2}+3x^{-2}-x^{1/3}.
$$

The square root requires $x\ge0$, the denominator $x^2$ excludes zero, and the real cube root imposes no additional restriction. Thus the original domain is $(0,\infty)$.

**Integration.** Each term is a power with exponent different from $-1$, so the power rule applies individually:

$$
\begin{aligned}
\int(2x^{1/2}+3x^{-2}-x^{1/3})\,dx
&=2\frac{x^{3/2}}{3/2}+3\frac{x^{-1}}{-1}-\frac{x^{4/3}}{4/3}+C \\
&=\frac43x^{3/2}-\frac3x-\frac34x^{4/3}+C.
\end{aligned}
$$

The result holds for $x>0$, with $C$ an arbitrary real constant.

**Verification.** The derivative of the proposed antiderivative is

$$
\begin{aligned}
\frac{d}{dx}\left(\frac43x^{3/2}-\frac3x-\frac34x^{4/3}+C\right)
&=2x^{1/2}+3x^{-2}-x^{1/3} \\
&=2\sqrt{x}+\frac3{x^2}-x^{1/3}.
\end{aligned}
$$

This recovers the original integrand on its entire domain.

# Problem 4. Substitution as Reversing the Chain Rule

## Question

Compute

$$
\int 2x(x^2+1)^4\,dx.
$$

Before calculating, identify a candidate for the new variable $u$ and show that its derivative appears in the integral. Finally, verify the result by differentiation.

> **Why this problem:** it teaches how to recognize substitution as reversing the chain rule.

## Solution

**Method selection.** The inner expression is $x^2+1$, and its derivative is exactly the remaining factor $2x$. Therefore substitution reverses the chain rule in this integral. Set

$$
u=x^2+1,\qquad \frac{du}{dx}=2x,\qquad du=2x\,dx.
$$

The substitution replaces the composite power by $u^4$:

$$
\begin{aligned}
\int 2x(x^2+1)^4\,dx
&=\int u^4\,du \\
&=\frac{u^5}{5}+C \\
&=\frac{(x^2+1)^5}{5}+C.
\end{aligned}
$$

The antiderivative holds on $\mathbb R$, where the polynomial integrand is defined.

**Verification.** By the chain rule,

$$
\frac{d}{dx}\left(\frac{(x^2+1)^5}{5}+C\right)
=\frac15\cdot5(x^2+1)^4\cdot2x
=2x(x^2+1)^4.
$$

The derivative is the original integrand, confirming the substitution and result.

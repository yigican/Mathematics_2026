# Problem 5. The Same Substitution in a Different Context

## Question

Compute

$$
\int xe^{x^2}\,dx.
$$

First compare the structure with Problem 4 and explain what is common despite the different appearance of the function.

> **Why this problem:** it shows that the substitution mechanism is recognized by structure, not by the type of function.

## Solution

**Comparison with Problem 4 before calculation.** Both integrands contain a composite function multiplied by the derivative of its inner expression, or a constant multiple of that derivative. In Problem 4 the inner expression was $x^2+1$, the outer function was the fourth power, and the multiplier was exactly $2x$. Here the inner expression is $x^2$, the outer function is the exponential, and the multiplier $x$ is half of the inner derivative $2x$. The same substitution method therefore applies.

Set

$$
u=x^2,\qquad du=2x\,dx,\qquad x\,dx=\frac12\,du.
$$

Substitution gives

$$
\begin{aligned}
\int xe^{x^2}\,dx
&=\frac12\int e^u\,du \\
&=\frac12e^u+C \\
&=\frac12e^{x^2}+C.
\end{aligned}
$$

The antiderivative is defined on $\mathbb R$.

**Verification.** Differentiating the result gives

$$
\frac{d}{dx}\left(\frac12e^{x^2}+C\right)
=\frac12e^{x^2}\cdot2x
=xe^{x^2}.
$$

The calculation illustrates that substitution depends on the structure of the composition and the presence of its inner derivative, not on whether the outer function is a power or an exponential.

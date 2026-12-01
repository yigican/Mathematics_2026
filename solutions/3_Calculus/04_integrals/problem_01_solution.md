# Problem 1. Antiderivative and Verification

## Question

For

$$
f(x)=3x^2-4x+5
$$

find one antiderivative $F(x)$. Write the entire family of antiderivatives, verify the result by differentiation, and explain the meaning of the constant $C$.

> **Why this problem:** it introduces integration as the inverse operation to differentiation.

## Solution

The integrand is a polynomial, so the sum rule and the power rule for integration apply term by term. For a power $x^n$ with $n\ne-1$, an antiderivative is $x^{n+1}/(n+1)$.

$$
\int(3x^2-4x+5)\,dx
=3\frac{x^3}{3}-4\frac{x^2}{2}+5x+C
=x^3-2x^2+5x+C.
$$

One antiderivative is $F(x)=x^3-2x^2+5x$. The entire family on $\mathbb R$ is

$$
F_C(x)=x^3-2x^2+5x+C,\qquad C\in\mathbb R.
$$

**Verification.** Differentiating the family gives

$$
F_C'(x)=3x^2-4x+5=f(x).
$$

The arbitrary constant $C$ accounts for the fact that the derivative of every constant is zero. Conversely, if two functions have the same derivative throughout an interval, the derivative of their difference is zero, so their difference is constant. This explains why the family contains all antiderivatives.

# Problem 3. Recognizing Basic Antiderivatives

## Question

Compute

$$
\int\left(2e^x+3\cos x-4\sin x\right)\,dx.
$$

Match each term with a known derivative and verify the entire result with one differentiation.

> **Why this problem:** it builds a catalogue of basic antiderivatives from known derivatives.

## Solution

The three terms match familiar derivatives:

- $(2e^x)'=2e^x$;
- $(3\sin x)'=3\cos x$;
- $(4\cos x)'=-4\sin x$.

By linearity of the integral,

$$
\int(2e^x+3\cos x-4\sin x)\,dx
=2e^x+3\sin x+4\cos x+C.
$$

The last term has a positive coefficient because differentiating cosine introduces a minus sign. The result is a family of antiderivatives for all real $x$.

**Verification.** Differentiating the entire expression at once gives

$$
\frac{d}{dx}(2e^x+3\sin x+4\cos x+C)
=2e^x+3\cos x-4\sin x.
$$

This equals the original integrand, and $C$ is an arbitrary real constant.

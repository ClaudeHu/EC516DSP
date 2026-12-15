# EC 516 Final: FIR Filter Types I–IV

Notation: $h[n]$ is real and causal with support $0 \le n \le M$. The order is $M$ and the length is $N = M + 1$.

$$
H(e^{j\omega}) = A(\omega) e^{-j\omega M/2 + j\beta} \qquad A(\omega) \text{ real, possibly negative}
$$

Lectures 12–14 write $R(\omega)$ for the Type I amplitude. The formula sheet gives only the **symmetry** and **length** rows below. Memorize the rest.

## 1. Main table

| | Type I | Type II | Type III | Type IV |
|---|---|---|---|---|
| **Symmetry** | symmetric | symmetric | antisymmetric | antisymmetric |
| **Length** $N$ | odd | even | odd | even |
| **Order** $M$ | even | odd | even | odd |
| **Condition** | $h[n] = h[M-n]$ | $h[n] = h[M-n]$ | $h[n] = -h[M-n]$ | $h[n] = -h[M-n]$ |
| **Midpoint** $M/2$ | on a sample | between samples | on a sample, $h[M/2] = 0$ | between samples |
| **Group delay** | $M/2$, integer | $M/2$, half-integer | $M/2$, integer | $M/2$, half-integer |
| **Phase offset** $\beta$ | $0$ | $0$ | $\pi/2$ | $\pi/2$ |
| **Amplitude** $A(\omega)$ | $\sum_{k=0}^{M/2} a_k \cos(\omega k)$ | $\sum_{k=1}^{(M+1)/2} b_k \cos(\omega(k - \frac{1}{2}))$ | $\sum_{k=1}^{M/2} c_k \sin(\omega k)$ | $\sum_{k=1}^{(M+1)/2} d_k \sin(\omega(k - \frac{1}{2}))$ |
| **Coefficients** | $a_0 = h[\frac{M}{2}]$ and $a_k = 2h[\frac{M}{2} - k]$ | $b_k = 2h[\frac{M+1}{2} - k]$ | $c_k = 2h[\frac{M}{2} - k]$ | $d_k = 2h[\frac{M+1}{2} - k]$ |
| **Forced zeros** | none | $z = -1$ | $z = 1$ and $z = -1$ | $z = 1$ |
| **Value at** $\omega = 0$ | free | free | $0$ | $0$ |
| **Value at** $\omega = \pi$ | free | $0$ | $0$ | free |
| **Lowpass** | yes | yes | no | no |
| **Highpass** | yes | no | no | yes |
| **Bandpass** | yes | yes | yes | yes |
| **Bandstop** | yes | no | no | no |
| $(-1)^n h[n]$ **becomes** | Type I | Type IV | Type III | Type II |
| **Small example** | $[1, 1, 1]$ | $[1, 1]$ | $[1, 0, -1]$ | $[1, -1]$ |
| **Its** $H(e^{j\omega})$ | $(1 + 2\cos\omega) e^{-j\omega}$ | $2\cos(\omega/2) e^{-j\omega/2}$ | $2j\sin(\omega) e^{-j\omega}$ | $2j\sin(\omega/2) e^{-j\omega/2}$ |

## 2. Why the zeros are forced

$$
h[n] = \pm h[M-n] \iff H(z) = \pm z^{-M} H(z^{-1})
$$

Substitute $z = 1$ and $z = -1$. Whenever the result is $H = -H$, that value must be 0.

| | At $z = 1$ | At $z = -1$ |
|---|---|---|
| **Type I** | $H(1) = H(1)$ | $H(-1) = H(-1)$ |
| **Type II** | $H(1) = H(1)$ | $H(-1) = -H(-1)$, so $0$ |
| **Type III** | $H(1) = -H(1)$, so $0$ | $H(-1) = -H(-1)$, so $0$ |
| **Type IV** | $H(1) = -H(1)$, so $0$ | $H(-1) = H(-1)$ |

A lowpass needs $H(1) \ne 0$, a highpass needs $H(-1) \ne 0$, and a bandstop needs both. That gives the yes/no rows of the main table.

All other zeros come in groups: if $z_0$ is a zero, so are $1/z_0$, $z_0^{\ast}$ and $1/z_0^{\ast}$.

## 3. Cascade of two types

Orders add, group delays add, and antisymmetric with antisymmetric gives symmetric.

| | I | II | III | IV |
|---|---|---|---|---|
| **I** | I | II | III | IV |
| **II** | II | I | IV | III |
| **III** | III | IV | I | II |
| **IV** | IV | III | II | I |

The zeros of both filters carry over. Type II with Type II is Type I, but it still has a double zero at $z = -1$, so it cannot be highpass.

## 4. Traps

- **Length or order.** The sheet classifies by length $N$, the textbook by order $M = N - 1$. Odd length means even order.
- **Phase delay.** For Types I and II, the phase delay equals the group delay $M/2$ where $A(\omega) \gt 0$. For Types III and IV it is $M/2 - \pi/(2\omega)$ for $\omega \gt 0$ where $A(\omega) \gt 0$, so it is not constant.
- **Sign changes of** $A(\omega)$. Each one makes the phase jump by $\pi$. The group delay stays $M/2$.
- **Support that does not start at 0.** For $n_1 \le n \le n_2$, the group delay is $(n_1 + n_2)/2$. The type still comes from the length and the symmetry.
- **Modulation by** $(-1)^n$. It swaps lowpass and highpass. It changes the type only when $M$ is odd: II and IV swap (MT2 3B: a Type II lowpass becomes a Type IV highpass).
- **PS05 5.58.** The official solution allows a Type I or Type IV lowpass for a symmetric highpass. The symmetry algebra is right, but Type IV has $H(e^{j0}) = 0$ and cannot be lowpass, so only Type I works in practice.
- **IIR.** A causal IIR filter cannot have generalized linear phase, so none of the four types applies to it.

Sources: formula sheet; Lectures 7, 8 and 10–14; MT2 3B; PS05 5.37 and 5.58; PS06 5.46 and 5.57; Oppenheim and Schafer, Section 5.7.

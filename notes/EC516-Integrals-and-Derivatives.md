# EC 516 Final: Integrals and Derivatives to Remember

A companion to `EC516-Final-Study-Note.md`. It collects every integral, derivative and limit that EC 516 actually uses, from the PS01–PS11 solutions, the Midterm 1 and Midterm 2 solutions, the notes and slides for Lectures 1–25, and the final formula sheet. Most of them are a two- or three-line step inside a 10-point part: an inverse DTFT of a band, a group delay, a spot value, or a derivative set to zero.

**Tags**, as in the main note:

- MT1 or MT2: used in a midterm solution.
- L: shown in that lecture.
- PS: used in a homework solution.
- Sheet: printed on the final formula sheet.
- Text: textbook only. Lowest priority.
- Derived: not written anywhere in the course, but one or two lines from something that is. Worth knowing because it saves time.

Filters are causal unless a problem says otherwise. Frequencies are in radians per sample, and delays are in samples.

**Contents**

0. Where calculus shows up
1. Integrals
2. Derivatives
3. Identities to know cold
4. Traps
5. What you can skip

## The short version

If you have ten minutes, know these:

1. $\int_{-\pi}^{\pi} e^{j\omega m} d\omega = 2\pi\delta[m]$ for integer m. Every inverse DTFT and both TDFT inverse relations reduce to it.
2. The antiderivative $e^{j\omega n}/(jn)$ divides by n, so always compute the $n = 0$ sample separately, or the $n = n_d$ sample after a delay.
3. A band integrates to a sinc: $\frac{1}{2\pi} \int_{-\omega_c}^{\omega_c} e^{j\omega n} d\omega = \frac{\sin(\omega_c n)}{\pi n}$, with value $\omega_c/\pi$ at $n = 0$.
4. Some integrals return one sample: $\int_{-\pi}^{\pi} X(e^{j\omega}) e^{j\omega n_0} d\omega = 2\pi x[n_0]$. Parseval turns energy sums into integrals and back.
5. Integration by parts: $\int_{-\pi}^{\pi} \omega e^{j\omega n} d\omega = \frac{2\pi(-1)^n}{jn}$ for $n \ne 0$, and 0 for $n = 0$.
6. Group delay is $\tau_g = -\frac{d}{d\omega} \arg H(e^{j\omega})$, taken on the unwrapped phase and ignoring the jumps of π where the amplitude changes sign.
7. Group delays add in a cascade. A zero on the unit circle contributes 1/2, and a pole contributes the negative of the same zero.
8. Differentiation in frequency: $n x[n] \longleftrightarrow j \frac{dX(e^{j\omega})}{d\omega}$, and in the z-domain $n x[n] \longleftrightarrow -z \frac{dX(z)}{dz}$.
9. Set a derivative to zero: $\partial E_I / \partial a_m = 0$ gives the PSM normal equations, and $dP/dx = 0$ gives the at most $L - 1$ interior extrema in minimax design.
10. The frequency-convolution (windowing) integral has a factor $\frac{1}{2\pi}$, which Lecture 2 leaves out.

---

## 0. Where calculus shows up

| Exam problem | Topic | What you integrate or differentiate | Evidence |
|---|---|---|---|
| 1 | Ideal and bandpass filters, fractional delay | Inverse DTFT of a band | PS02 2.37, PS02 2.45, L6 |
| 1 | Spot values and energy | $\int X d\omega$ and Parseval | PS04 2.55 |
| 1 | Group delay and phase delay | Derivative of the phase | L7, L8, MT1 1C, MT2 1D, PS04 5.63, PS06 5.46, PS07 |
| 1 and 3 | Removable singularities | Limits and L'Hôpital | PS02 2.37, PS02 2.45, PS10 P3 |
| 2 | Minimax FIR design | $dP/dx = 0$ and the chain rule in $x = \cos\omega$ | L13, MT2 2B, PS07 |
| 2 | All-pass filters and cascades | Group delays add | L10, PS06 5.46 |
| 3 | TDFT | Inverse relations and the windowing integral | L19, PS10 P5 |
| 3 | Cepstrum | Log integral, integration by parts, log series | L20, PS11 P1, PS11 P2 |
| 3 | Parametric signal modeling | $\partial E_I / \partial a_m = 0$ | L21, Sheet |
| Sheet only | 2-D DSP | Separable double integrals | L22, Sheet |

---

## 1. Integrals

### 1.1 The orthogonality integral

$$
\int_{-\pi}^{\pi} e^{j\omega m} d\omega = 2\pi \delta[m] \qquad m \text{ an integer}
$$

[L2, PS10 P5, PS11 P2]. For $m \ne 0$ the antiderivative gives $\frac{e^{j\pi m} - e^{-j\pi m}}{jm} = \frac{2\sin(\pi m)}{m} = 0$; for $m = 0$ the integrand is 1.

- It is why the sheet's inverse DTFT works: substitute the DTFT sum, swap the sum and the integral, and only the term $k = n$ survives.
- Swapping a finite sum and an integral is always allowed, and PS10 P5 does exactly this. An infinite sum needs convergence, which absolute summability gives.
- Any interval of length $2\pi$ works, such as $[0, 2\pi)$.

**Real form** [Derived]. For integers $k, m \ge 0$:

$$
\int_{-\pi}^{\pi} \cos(k\omega) \cos(m\omega) d\omega = \pi \left(\delta[k - m] + \delta[k + m]\right) \qquad \int_{-\pi}^{\pi} \sin(k\omega) \cos(m\omega) d\omega = 0
$$

So the first integral is $2\pi$ when $k = m = 0$, $\pi$ when $k = m \ge 1$, and 0 otherwise. With it, a Type I amplitude $A(e^{j\omega}) = \sum_k a[k] \cos(k\omega)$ has $\int_{-\pi}^{\pi} A^2 d\omega = 2\pi a[0]^2 + \pi \sum_{k \ge 1} a[k]^2$, which equals $2\pi \sum_n h[n]^2$ by Parseval. For the PS07 filter $h = [1/3, 1/3, 1/3]$ both give $2\pi/3$.

### 1.2 Inverse DTFT of a band: where every sinc comes from

For $n \ne 0$, $\int e^{j\omega n} d\omega = \frac{e^{j\omega n}}{jn}$. Over a symmetric band:

$$
\frac{1}{2\pi} \int_{-\omega_c}^{\omega_c} e^{j\omega n} d\omega = \frac{e^{j\omega_c n} - e^{-j\omega_c n}}{2\pi j n} = \frac{\sin(\omega_c n)}{\pi n} \qquad \frac{1}{2\pi} \int_{-\omega_c}^{\omega_c} 1 d\omega = \frac{\omega_c}{\pi} \text{ at } n = 0
$$

[Sheet, PS02 2.45]. The sheet has this pair already. What matters is the method, because it handles any band.

**Gain and delay** [PS02 2.37]. $G e^{-j\omega n_d}$ on the band replaces n by $n - n_d$, giving $G \frac{\sin\left(\omega_c (n - n_d)\right)}{\pi (n - n_d)}$, with value $G\omega_c/\pi$ at $n = n_d$.

**Two symmetric pieces** [PS02 2.37]. A band $a \lt \vert\omega\vert \lt b$ combines into a cosine integral, because the sine parts cancel:

$$
\frac{1}{2\pi} \left( \int_{-b}^{-a} + \int_{a}^{b} \right) e^{j\omega m} d\omega = \frac{1}{\pi} \int_{a}^{b} \cos(\omega m) d\omega = \frac{\sin(bm) - \sin(am)}{\pi m} \qquad \frac{b - a}{\pi} \text{ at } m = 0
$$

PS02 2.37 has $H(e^{j\omega}) = 2e^{-j\omega}$ on $0.25\pi \lt \vert\omega\vert \lt 0.5\pi$. With gain 2 and $m = n - 1$:

$$
h[n] = \frac{2\sin\left(0.5\pi(n - 1)\right) - 2\sin\left(0.25\pi(n - 1)\right)}{\pi(n - 1)} \qquad h[1] = 2(0.5) - 2(0.25) = 0.5
$$

**One-sided band** [Derived]. A complex filter that passes only $\omega_0 - B \lt \omega \lt \omega_0 + B$, like one row of the TDFT filter bank:

$$
\frac{1}{2\pi} \int_{\omega_0 - B}^{\omega_0 + B} e^{j\omega n} d\omega = e^{j\omega_0 n} \frac{\sin(Bn)}{\pi n}
$$

That is a lowpass sinc of half-width B, modulated to $\omega_0$, as the sheet's frequency-shift property predicts.

**Non-integer delay** [L6]. The same integral with a real $t_0$ gives the fractional-delay impulse response:

$$
\frac{1}{2\pi} \int_{-\pi}^{\pi} e^{-j\omega t_0} e^{j\omega n} d\omega = \frac{\sin\left(\pi(n - t_0)\right)}{\pi(n - t_0)}
$$

For integer $t_0$ this is $\delta[n - t_0]$, by orthogonality. For non-integer $t_0$ every sample is nonzero. In continuous time the same integral gives the envelope of $\delta[n]$: $x_e(t) = \frac{1}{2\pi} \int_{-\pi}^{\pi} e^{j\Omega t} d\Omega = \frac{\sin(\pi t)}{\pi t}$ [L6].

**Shortcut.** Before integrating, check whether the sheet's sinc pair plus its shift and modulation properties already give the answer. PS02 2.37, for instance, is two delayed lowpass filters subtracted: $h[n] = 2h_{0.5\pi}[n - 1] - 2h_{0.25\pi}[n - 1]$, where $h_{\omega_c}[n] = \sin(\omega_c n)/(\pi n)$.

**Trap** [MT1 2D]. The integral only describes a band inside one period. $\sin(4.5\pi n)/(\pi n)$ is not an ideal lowpass with cutoff $4.5\pi$: it equals $\sin(0.5\pi n)/(\pi n)$ for $n \ne 0$ but is 4.5 at $n = 0$. See the main note, Section 6.

### 1.3 Impulses in frequency: the sifting property

$$
\int_{-\pi}^{\pi} F(\omega) \delta(\omega - \omega_0) d\omega = F(\omega_0) \qquad -\pi \lt \omega_0 \lt \pi
$$

- The sheet's line spectrum inverts this way: $\frac{1}{2\pi} \int 2\pi\delta(\omega - \omega_0) e^{j\omega n} d\omega = e^{j\omega_0 n}$ [L2, Sheet].
- In one period, $\cos(\omega_0 n) \longleftrightarrow \pi\left[\delta(\omega - \omega_0) + \delta(\omega + \omega_0)\right]$.
- **Endpoint trap.** $(-1)^n = e^{j\pi n}$ has one impulse per period, at $\omega = \pi$. On the closed interval $[-\pi, \pi]$ the periodic impulse train has copies at both $-\pi$ and $\pi$, which doubles the answer. Integrate over a half-open period such as $(-\pi, \pi]$.
- **Continuous time** [L24]. $x(t) \delta(t - kT) = x(kT) \delta(t - kT)$ and $\int x(t) \delta(t - t_0) dt = x(t_0)$. That is why the sampled signal $g(t)$ keeps only the values $x(kT)$.

**Frequency convolution with a line** [L2, L19]. The windowing theorem is a convolution integral over one period:

$$
x[n] w[n] \longleftrightarrow \frac{1}{2\pi} \int_{-\pi}^{\pi} X(e^{j\theta}) W(e^{j(\omega - \theta)}) d\theta
$$

If $X(e^{j\theta}) = 2\pi\delta(\theta - \omega_0)$, sifting leaves $W(e^{j(\omega - \omega_0)})$: windowing a sinusoid puts a copy of the window's transform at $\omega_0$. Two sinusoids must be farther apart than the main-lobe width, about $4\pi/N_w$, to show up as two peaks [L19].

Lecture 2 writes this integral without the $\frac{1}{2\pi}$, but the correct theorem has it. Check with $w[n] = 1$ for all n: then $W = 2\pi\delta(\omega)$ in one period, and the integral must return $X(e^{j\omega})$.

### 1.4 Integrals that return one sample

$$
\int_{-\pi}^{\pi} X(e^{j\omega}) d\omega = 2\pi x[0] \qquad \int_{-\pi}^{\pi} X(e^{j\omega}) e^{j\omega n_0} d\omega = 2\pi x[n_0] \qquad \int_{-\pi}^{\pi} X(e^{j\omega}) \cos(\omega n_0) d\omega = \pi \left(x[n_0] + x[-n_0]\right)
$$

[Sheet, PS04 2.55d; the third is derived]. These are the inverse DTFT evaluated at one n, so you never need $X(e^{j\omega})$ itself. In PS04 2.55d, $x[0] = 1$, so $\int X d\omega = 2\pi$.

### 1.5 Energy integrals: Parseval

$$
\frac{1}{2\pi} \int_{-\pi}^{\pi} \left\vert X(e^{j\omega}) \right\vert^2 d\omega = \sum_{n} \vert x[n] \vert^2 \qquad \frac{1}{2\pi} \int_{-\pi}^{\pi} X(e^{j\omega}) Y^{\ast}(e^{j\omega}) d\omega = \sum_{n} x[n] y^{\ast}[n]
$$

[Text 2.9.5]. PS05 5.37's unit-energy condition is the time-domain side of the first identity.

- The ideal lowpass has energy $\frac{1}{2\pi} \cdot 2\omega_c = \frac{\omega_c}{\pi}$, so $\sum_n \left(\frac{\sin(\omega_c n)}{\pi n}\right)^2 = \frac{\omega_c}{\pi}$. A hard sum becomes an easy integral.
- Combined with differentiation in frequency, Section 2.3 [Text]: $\int_{-\pi}^{\pi} \left\vert \frac{dX(e^{j\omega})}{d\omega} \right\vert^2 d\omega = 2\pi \sum_n n^2 \vert x[n] \vert^2$.

### 1.6 Integration by parts

$$
\int_{-\pi}^{\pi} \omega e^{j\omega n} d\omega = \frac{2\pi\cos(\pi n)}{jn} = \frac{2\pi(-1)^n}{jn} \quad n \ne 0 \qquad \int_{-\pi}^{\pi} \omega d\omega = 0 \quad n = 0
$$

[L20, PS11 P2]. With $u = \omega$ and $dv = e^{j\omega n} d\omega$, so that $v = e^{j\omega n}/(jn)$:

$$
\int_{-\pi}^{\pi} \omega e^{j\omega n} d\omega = \frac{\omega e^{j\omega n}}{jn} \Bigg\vert_{-\pi}^{\pi} - \frac{1}{jn} \int_{-\pi}^{\pi} e^{j\omega n} d\omega = \frac{\pi\left(e^{j\pi n} + e^{-j\pi n}\right)}{jn} - 0
$$

The second integral vanishes by orthogonality because $n \ne 0$. The same integral serves three spectra:

| Spectrum on $(-\pi, \pi)$ | Inverse DTFT for $n \ne 0$ | At $n = 0$ | Source |
|---|---|---|---|
| $-j\omega n_0$, the log of a delay | $-n_0 (-1)^n / n$ | 0 | L20, PS11 P2 |
| $j\omega$, the ideal differentiator | $(-1)^n / n$ | 0 | Text Ch. 7 |
| $\vert\omega\vert$, a triangle | $\left((-1)^n - 1\right) / (\pi n^2)$ | $\pi/2$ | Derived |

The triangle uses the even form, $\frac{1}{\pi} \int_{0}^{\pi} \omega \cos(\omega n) d\omega$, with $\int \omega \cos(\omega n) d\omega = \frac{\omega \sin(\omega n)}{n} + \frac{\cos(\omega n)}{n^2}$.

### 1.7 Odd and even integrands

- Over $[-\pi, \pi]$ an odd integrand integrates to 0, and an even one to twice its integral over $[0, \pi]$ [PS11 P1, PS02 2.37].
- Odd times even is odd. Odd times odd, and even times even, are even.

**Why a real signal's cepstrum is real** [PS11 P1]. For real $x[n]$, $\log\vert X(e^{j\omega}) \vert$ is even and the unwrapped phase is odd. Multiply $\log X = \log\vert X \vert + j \arg X$ by $e^{j\omega n} = \cos(\omega n) + j\sin(\omega n)$. The imaginary part, $\log\vert X \vert \sin(\omega n) + \arg X \cos(\omega n)$, is odd and integrates to 0. What is left is real:

$$
\hat{x}[n] = \frac{1}{2\pi} \int_{-\pi}^{\pi} \left[ \log\left\vert X(e^{j\omega}) \right\vert \cos(\omega n) - \arg X(e^{j\omega}) \sin(\omega n) \right] d\omega
$$

### 1.8 The log series is the integrated geometric series

The cepstrum's key series follows from the sheet's ISF, integrated term by term from 0 to v:

$$
\frac{d}{dv} \log(1 - v) = -\frac{1}{1 - v} = -\sum_{k=0}^{\infty} v^k \quad \Longrightarrow \quad \log(1 - v) = -\sum_{k=1}^{\infty} \frac{v^k}{k} \qquad \vert v \vert \lt 1
$$

[L20, Sheet ISF; the link is derived]. The constant is fixed by $\log 1 = 0$. With the sheet's $\hat{X}(z) = \log X(z)$, each first-order factor gives one cepstrum term:

| Factor of $X(z)$, with $\vert a \vert \lt 1$ and $\vert b \vert \lt 1$ | Its contribution to $\hat{x}[n]$ | Side |
|---|---|---|
| $1 - a z^{-1}$, a zero inside | $-\frac{a^n}{n} u[n-1]$ | causal |
| $\frac{1}{1 - a z^{-1}}$, a pole inside | $\frac{a^n}{n} u[n-1]$ | causal |
| $1 - b z$, a zero outside at $1/b$ | $\frac{b^{-n}}{n} u[-n-1]$ | anticausal |
| $\frac{1}{1 - b z}$, a pole outside at $1/b$ | $-\frac{b^{-n}}{n} u[-n-1]$ | anticausal |
| a gain $A \gt 0$ | $\log A \cdot \delta[n]$ | at $n = 0$ |

The Lecture 20 example, $1 - \tfrac{1}{2} z^{-1}$, is the first row with $a = 1/2$. Logs add, so a product of factors gives the sum of their rows.

### 1.9 TDFT integrals (Problem 3)

**Inverse relation I** [L19, PS10 P5]. Integrate the sheet's definition over one period and use Section 1.1:

$$
\int_{-\pi}^{\pi} X_w[n, \omega) d\omega = \sum_{m=0}^{N_w - 1} w[m] x[n + m] \int_{-\pi}^{\pi} e^{-j\omega m} d\omega = 2\pi w[0] x[n]
$$

More generally, inverting column n at index m gives $\frac{1}{2\pi} \int_{-\pi}^{\pi} X_w[n, \omega) e^{j\omega m} d\omega = w[m] x[n + m]$.

**Inverse relation II** [L19]. Invert the column at time m at index $n - m$ to get $w[n - m] x[n]$, then sum over all columns:

$$
\sum_{m=-\infty}^{\infty} \frac{1}{2\pi} \int_{-\pi}^{\pi} X_w[m, \omega) e^{j\omega(n - m)} d\omega = x[n] \sum_{m=-\infty}^{\infty} w[n - m] = W(e^{j0}) x[n]
$$

**Windowed sinusoid** [L19, derived]. No integral is needed. For $x[n] = e^{j\omega_0 n}$, the sheet's definition gives $X_w[n, \omega) = e^{j\omega_0 n} W(e^{j(\omega - \omega_0)})$: the window's transform, centered at $\omega_0$.

### 1.10 2-D integrals (sheet page 3)

The sheet gives the 2-D DTFT but not its inverse, which is the 1-D inverse applied in each variable [Derived]:

$$
x[n_1, n_2] = \frac{1}{(2\pi)^2} \int_{-\pi}^{\pi} \int_{-\pi}^{\pi} X(e^{j\omega_1}, e^{j\omega_2}) e^{j(\omega_1 n_1 + \omega_2 n_2)} d\omega_1 d\omega_2
$$

- A separable integrand splits into a product of 1-D integrals. That is how the rectangular ideal lowpass becomes the product of two sincs [L22], with value $\Omega_1 \Omega_2 / \pi^2$ at the origin.
- Orthogonality holds in each variable: $\int_{-\pi}^{\pi} \int_{-\pi}^{\pi} e^{j(\omega_1 m_1 + \omega_2 m_2)} d\omega_1 d\omega_2 = (2\pi)^2 \delta[m_1] \delta[m_2]$.
- One sample: $\int_{-\pi}^{\pi} \int_{-\pi}^{\pi} X(e^{j\omega_1}, e^{j\omega_2}) d\omega_1 d\omega_2 = (2\pi)^2 x[0, 0]$.
- A passband that is not a rectangle, such as a disk, is not separable, so it does not split.

---

## 2. Derivatives

### 2.1 Group delay and phase delay

$$
\tau_g(\omega) = -\frac{d}{d\omega} \arg H(e^{j\omega}) \qquad \tau_p(\omega) = -\frac{\arg H(e^{j\omega})}{\omega}
$$

[L6, L7, L8, MT1 1C, MT2 1D, PS04 5.63, PS06 5.46, PS07]

**How to differentiate the phase correctly**

- Use the continuous (unwrapped) phase. Jumps of $2\pi$ from the principal value, and jumps of $\pi$ where a real amplitude $A(e^{j\omega})$ changes sign, are not part of the derivative [L8, PS06 5.46].
- Where $H(e^{j\omega}) = 0$ the phase is undefined. Lecture 8 calls the derivative there irrelevant and picks it equal to the constant around it.
- Phases add in a cascade, so group delays add. Since $\arg(1/H) = -\arg H$, a pole contributes the negative of the same zero.
- A constant phase, such as $\pi/2$ from a factor j or $\pi$ from a negative gain, has zero derivative.
- For real $h[n]$ the phase is odd, so the group delay is even in ω.

**The cases in the solutions**

| Phase for $\omega \gt 0$ | Group delay | Phase delay | Source |
|---|---|---|---|
| $-\omega n_0$, a pure delay | $n_0$ | $n_0$ | L6 |
| $-0.75\omega$ | 0.75 | 0.75 | MT2 1D |
| $-\omega$, the 3-point symmetric filter | 1 | 1 | PS07 |
| $\pi/2 - \omega (M_1 + M_2)/2$ | $(M_1 + M_2)/2$ | $(M_1 + M_2)/2 - \pi/(2\omega)$ | PS06 5.46 |
| $-\phi_0 - \omega n_d$ | $n_d$ | $n_d + \phi_0/\omega$ | PS04 5.63 |
| $-\alpha\omega + \beta$, generalized linear phase | α | $\alpha - \beta/\omega$ | L7, L8 |

Phase delay equals group delay at every ω only when the phase line passes through the origin, that is $\beta = 0$ [L7, MT2 1D].

**What the group delay means** [PS04 5.63]. A first-order Taylor expansion of the phase around the carrier frequency:

$$
\arg H(e^{j\omega}) \approx \arg H(e^{j\omega_0}) - \tau_g(\omega_0)(\omega - \omega_0)
$$

So the envelope of $s[n]\cos(\omega_0 n)$ is delayed by $\tau_g(\omega_0)$, and the carrier by $\tau_p(\omega_0)$.

**Back from group delay to phase** [Derived]. Integrating undoes the derivative, up to a constant:

$$
\arg H(e^{j\omega}) = \arg H(e^{j\omega_1}) - \int_{\omega_1}^{\omega} \tau_g(\theta) d\theta
$$

A constant group delay α only fixes the phase as $-\alpha\omega + \beta$, which is why constant group delay does not imply constant phase delay [L7].

**Near zero frequency** [Derived]. If $\arg H(e^{j0}) = 0$, L'Hôpital gives $\tau_p(\omega) \to \tau_g(0)$ as $\omega \to 0$.

### 2.2 Group delay of first-order factors

[Text 5.3.1; the phase formula is PS02 2.32's]. With $\frac{d}{du} \arctan u = \frac{1}{1 + u^2}$ and the chain rule, for real a:

$$
\arg \frac{1}{1 - a e^{-j\omega}} = -\arctan\left(\frac{a\sin\omega}{1 - a\cos\omega}\right) \quad \Longrightarrow \quad \tau_g(\omega) = \frac{a\cos\omega - a^2}{1 - 2a\cos\omega + a^2}
$$

At $\omega = 0$ this is $\frac{a}{1 - a}$, and at $\omega = \pi$ it is $-\frac{a}{1 + a}$; for $a = 0.5$ those are 1 and $-1/3$. A pole at a negative a gives a negative group delay at $\omega = 0$.

For a zero or a pole at $c = re^{j\theta}$, with the factor $1 - c e^{-j\omega}$:

$$
\tau_g\left[1 - re^{j\theta} e^{-j\omega}\right] = \frac{r^2 - r\cos(\omega - \theta)}{1 + r^2 - 2r\cos(\omega - \theta)} \qquad \tau_g\left[\frac{1}{1 - re^{j\theta} e^{-j\omega}}\right] = -\frac{r^2 - r\cos(\omega - \theta)}{1 + r^2 - 2r\cos(\omega - \theta)}
$$

The denominator is $\left\vert 1 - re^{j\theta} e^{-j\omega} \right\vert^2$. Special cases worth knowing [Derived]:

- **A zero on the unit circle**, $r = 1$, contributes exactly $\frac{1}{2}$ at every $\omega \ne \theta$. So $1 \pm e^{-j\omega}$, whose half-angle forms are $2\cos(\omega/2) e^{-j\omega/2}$ and $2j\sin(\omega/2) e^{-j\omega/2}$, has group delay 1/2 [L2].
- **A zero and its mirror image**, at c and at $1/c^{\ast}$, contribute exactly 1 together. Every zero of a generalized-linear-phase FIR filter is on the circle or in such a pair, so its M zeros give $M/2$, the familiar delay.
- **A factor** $z^{-1}$, a pole at the origin, adds 1.

**First-order all-pass** [L10, Text 5.5]. For $H_{ap}(z) = \frac{z^{-1} - a^{\ast}}{1 - a z^{-1}}$ with $a = re^{j\theta}$ and $r \lt 1$, the zero at $1/a^{\ast}$ and the pole at a combine to a group delay that is positive everywhere, with peak $\frac{1 + r}{1 - r}$ at $\omega = \theta$:

$$
\tau_g(\omega) = \frac{1 - r^2}{1 + r^2 - 2r\cos(\omega - \theta)} \gt 0
$$

**Two shortcuts for any filter** [Derived from Section 2.3]:

$$
\tau_g(\omega) = \mathrm{Re} \left\lbrace \frac{\mathrm{DTFT}\lbrace n h[n] \rbrace}{H(e^{j\omega})} \right\rbrace \qquad \tau_g(0) = \frac{\sum_n n h[n]}{\sum_n h[n]} \text{ for real } h[n]
$$

The first comes from $\frac{d}{d\omega} \log H = \frac{1}{H} \frac{dH}{d\omega}$, whose imaginary part is the derivative of the phase. The second says the group delay at DC is the center of mass of $h[n]$: $M/2$ for a symmetric FIR filter, and $a/(1 - a)$ for $a^n u[n]$.

### 2.3 Differentiation properties

$$
n x[n] \longleftrightarrow j \frac{dX(e^{j\omega})}{d\omega} \qquad n x[n] \longleftrightarrow -z \frac{dX(z)}{dz} \text{ with the same ROC}
$$

[Text 2.9.4, Text 3.4.4]. Lecture 20's crossed-out derivative method uses the first in the form $-jn x[n] \longleftrightarrow \frac{dX(e^{j\omega})}{d\omega}$. Both come from differentiating the transform sum term by term, using $\frac{d}{d\omega} e^{-j\omega n} = -jn e^{-j\omega n}$ and $\frac{d}{dz} z^{-n} = -n z^{-n-1}$.

- Example, from the main note's Section 1.2: $-z \frac{d}{dz} \frac{1}{1 - a z^{-1}} = -z \cdot \frac{-a z^{-2}}{\left(1 - a z^{-1}\right)^2} = \frac{a z^{-1}}{\left(1 - a z^{-1}\right)^2}$, so $n a^n u[n] \longleftrightarrow \frac{a z^{-1}}{\left(1 - a z^{-1}\right)^2}$.
- Moments: $\sum_n x[n] = X(e^{j0})$ and $\sum_n n x[n] = j \frac{dX(e^{j\omega})}{d\omega} \Big\vert_{\omega = 0}$.

### 2.4 Least squares: set the partial derivatives to zero (PSM)

[L21, Sheet]. The sheet's $E_I$ is a quadratic in $a_1, \ldots, a_P$, so its minimum is where every partial derivative vanishes. Lecture 21 boxes this step; the algebra after it was crossed out.

$$
\frac{\partial E_I}{\partial a_m} = 2 \sum_{n=0}^{\infty} e[n] x[n - m] = 0 \qquad e[n] = x[n] + \sum_{k=1}^{P} a_k x[n-k] \qquad m = 1, \ldots, P
$$

Expanding $e[n]$ turns each equation into a normal equation, $r[m] + \sum_k a_k r[m - k] = 0$.

**P = 1, start to finish.** With $r[m] = \sum_n x[n] x[n - m]$:

$$
E_I(a_1) = \sum_{n} \left(x[n] + a_1 x[n-1]\right)^2 = r[0] + 2a_1 r[1] + a_1^2 r[0] \qquad \frac{dE_I}{da_1} = 2r[1] + 2a_1 r[0] = 0 \quad \Longrightarrow \quad a_1 = -\frac{r[1]}{r[0]}
$$

The second derivative, $2r[0]$, is positive, so this is a minimum: $E_{\min} = r[0] - r[1]^2/r[0]$, the value chosen for $G^2$. Differentiate with respect to the $a_k$ only; G is set afterwards.

The same move, setting a gradient to zero, gives the least-squares step of OMP in compressed sampling [L24]: minimizing $\Vert y - A_S s \Vert_2^2$ over the chosen columns gives $A_S^H A_S s = A_S^H y$.

### 2.5 Minimax design: extrema are where the derivative is zero

[L13, MT2 2B, PS07]

- A polynomial $P(x)$ of order L has at most $L - 1$ interior extrema, the points where $\frac{dP}{dx} = 0$. Lecture 13 adds the 4 band edges to get $L + 3$ candidate alternation points.
- PS07's $P(x) = b + ax$ has a constant slope, so it has no interior extrema, and only the band edges are candidates.
- For $L = 2$, $P(x) = d_0 + d_1 x + d_2 x^2$ has one interior extremum, at $x = -d_1/(2d_2)$; it is a candidate only if it lies inside a band.
- After solving, check $\vert E(x) \vert \le \delta$ at the band edges and wherever $E'(x) = 0$.

The amplitude is $A(e^{j\omega}) = P(\cos\omega)$, and the chain rule gives its slope:

$$
\frac{dA}{d\omega} = -\sin\omega \cdot P'(\cos\omega)
$$

The slope is zero at $\omega = 0$ and $\omega = \pi$ whatever P is. That is why both are always extrema of a Type I amplitude [MT2 2B]. The other extrema in $(0, \pi)$ are where $P'(\cos\omega) = 0$.

### 2.6 Monotone magnitude of first-order filters

[L8, L9, PS02 2.32; derived]

$$
\frac{d}{d\omega} \left\vert 1 - a e^{-j\omega} \right\vert^2 = \frac{d}{d\omega} \left(1 - 2a\cos\omega + a^2\right) = 2a\sin\omega
$$

For real a the sign does not change on $(0, \pi)$, so the magnitude is monotone there, with its extremes at $\omega = 0$ and $\omega = \pi$. A zero factor with $a \gt 0$ rises, which is highpass; a pole factor $1/(1 - a e^{-j\omega})$ with $a \gt 0$ falls, which is lowpass. For $a \lt 0$ both reverse.

**Butterworth** [Text, lowest priority]. $\vert H_B(j\Omega) \vert^2 = 1/\left(1 + (\Omega/\omega_c)^{2N}\right)$ falls monotonically for $\Omega \gt 0$, and its first $2N - 1$ derivatives vanish at $\Omega = 0$, which is what maximally flat means. Lecture 14 does not state this.

### 2.7 Limits: L'Hôpital and small angles

$$
\lim_{x \to x_0} \frac{f(x)}{g(x)} = \lim_{x \to x_0} \frac{f'(x)}{g'(x)} \qquad \text{when } f(x_0) = g(x_0) = 0
$$

Treat n as a continuous variable when you apply it to a sinc.

| Expression | Undefined at | Value there | Source |
|---|---|---|---|
| $\frac{\sin(\omega_c n)}{\pi n}$ | $n = 0$ | $\frac{\omega_c}{\pi}$ | PS02 2.45 |
| $\frac{\sin(bm) - \sin(am)}{\pi m}$ | $m = 0$ | $\frac{b - a}{\pi}$ | PS02 2.37 |
| $\frac{\sin(N\omega/2)}{\sin(\omega/2)}$ | $\omega = 0$ | N | PS10 P3 |
| $\frac{1 - \alpha^N}{1 - \alpha}$ | $\alpha = 1$ | N | Sheet (FSF) |
| $\frac{\sin\left(\pi(n - t_0)\right)}{\pi(n - t_0)}$ | $n = t_0$, for integer $t_0$ only | 1 | L6 |
| $-\frac{\arg H(e^{j\omega})}{\omega}$ | $\omega = 0$ | $\tau_g(0)$, if $\arg H(e^{j0}) = 0$ | Derived |
| $\tan(\omega/2)$ | small ω | about $\omega/2$, so the BLT is nearly linear at low frequencies | Derived |

Small-angle forms: $\sin x \approx x$, $\tan x \approx x$, $\cos x \approx 1 - x^2/2$ and $\log(1 + v) \approx v$.

### 2.8 Low priority: derivatives in the cepstrum

Lecture 20 crossed out the derivative and recursive methods, which compute the cepstrum without unwrapping the phase. For completeness:

$$
\frac{d\hat{X}(e^{j\omega})}{d\omega} = \frac{1}{X(e^{j\omega})} \frac{dX(e^{j\omega})}{d\omega} \quad \Longrightarrow \quad n \hat{x}[n] \longleftrightarrow \frac{\mathrm{DTFT}\lbrace n x[n] \rbrace}{X(e^{j\omega})}
$$

---

## 3. Identities to know cold

**Derivatives**

$$
\frac{d}{d\omega} e^{-j\omega n} = -jn e^{-j\omega n} \qquad \frac{d}{d\omega} \cos(k\omega) = -k\sin(k\omega) \qquad \frac{d}{d\omega} \sin(k\omega) = k\cos(k\omega)
$$

$$
\frac{d}{du} \arctan u = \frac{1}{1 + u^2} \qquad \frac{d}{dz} z^{-k} = -k z^{-k-1} \qquad \frac{d}{dv} \log(1 - v) = -\frac{1}{1 - v} \qquad \frac{d}{d\omega} \log X = \frac{1}{X} \frac{dX}{d\omega}
$$

**Integrals**, for $n \ne 0$

$$
\int e^{j\omega n} d\omega = \frac{e^{j\omega n}}{jn} \qquad \int \cos(\omega n) d\omega = \frac{\sin(\omega n)}{n} \qquad \int \sin(\omega n) d\omega = -\frac{\cos(\omega n)}{n}
$$

$$
\int \omega \cos(\omega n) d\omega = \frac{\omega\sin(\omega n)}{n} + \frac{\cos(\omega n)}{n^2} \qquad \int \omega \sin(\omega n) d\omega = -\frac{\omega\cos(\omega n)}{n} + \frac{\sin(\omega n)}{n^2} \qquad \int u dv = uv - \int v du
$$

**Euler facts for integer n**, from the main note's Section 4.1: $e^{j\pi n} = (-1)^n = \cos(\pi n)$ and $\sin(\pi n) = 0$; $e^{ja} + e^{-ja} = 2\cos a$ and $e^{ja} - e^{-ja} = 2j\sin a$.

---

## 4. Traps

1. **Dividing by n.** The antiderivative $e^{j\omega n}/(jn)$ fails at $n = 0$. Compute that sample separately, or the $n = n_d$ sample after a delay, by integrating 1 directly or by L'Hôpital [PS02 2.37, PS11 P2].
2. **Wrapped phase.** Differentiate the unwrapped phase, and skip the jumps of π where the amplitude changes sign [L8, PS06 5.46, PS04 2.55c].
3. **The minus sign.** $\tau_g = -\frac{d}{d\omega} \arg H$, so a phase that falls with ω means a positive delay.
4. **The missing 1/(2π).** Lecture 2 writes the frequency-convolution integral without it; the correct theorem has it. See Section 1.3.
5. **Bands outside one period.** Reduce frequencies to $(-\pi, \pi]$ first. A sinc with a cutoff above π is not an ideal lowpass [MT1 2D].
6. **Impulses at ±π.** Count each one once per period by integrating over a half-open interval. See Section 1.3.
7. **Zeros on the unit circle.** The phase, and so the group delay, is undefined exactly at the zero; use the value around it [L8].
8. **Phase delay is not group delay** unless the phase line passes through the origin [L7, MT2 1D].
9. **PSM.** Differentiate with respect to $a_m$ only, then set $G^2$ to the minimum. In the sheet's $E_I$, $x[n]$ is the data [L21, Sheet].
10. **The chain rule in minimax.** $\frac{d}{d\omega} P(\cos\omega)$ carries the factor $-\sin\omega$, which is what makes $\omega = 0$ and $\omega = \pi$ extrema [MT2 2B].

---

## 5. What you can skip

- The contour integral for the inverse z-transform [Text Ch. 3]: partial fractions and power series cover every course problem.
- The derivative and recursive cepstrum methods, and the PSM derivation slides, which were crossed out in Lectures 20 and 21.
- Butterworth maximal flatness [Text] and Hilbert-transform integrals [Ch. 12].
- Continuous-time Fourier and Laplace integrals: the bilinear transformation is a substitution, and the fractional-delay envelope needs only the box integral of Section 1.2.

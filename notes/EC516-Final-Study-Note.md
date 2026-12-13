# EC 516 Final Exam Study Note (Fall 2026)

Built from the PS01–PS11 solutions, the Midterm 1 and Midterm 2 solutions, both midterm formula sheets, and the notes and slides for Lectures 1–25. Section numbers refer to Oppenheim and Schafer, *Discrete-Time Signal Processing*, 3rd edition.

## Exam format

From the Lecture 25 notes:

- Wednesday, December 16, 9:00 am, CDS 262. Arrive by 8:50. One hour (without accommodations).
- Problem 1: 4 parts, 40 points, Midterm 1 material (Lectures 1–9).
- Problem 2: 4 parts, 40 points, Midterm 2 material (Lectures 10–18).
- Problem 3: 2 parts, 20 points, contextual: TDFT, cepstrum, parametric signal modeling (PSM), wavelet transform, compressed sampling, ML for DSP (Lectures 19–25).

That is ten 10-point parts in 60 minutes, the same 4 + 4 + 2 layout as both midterms. Budget about 5 minutes per part and keep 10 minutes to check your work. Midterm parts were "sketch", "specify" or "determine" questions that take a few lines once you know the right formula.

**Tags.** Every item says where it came from:

- MT1 or MT2: used in a midterm solution. Review these first.
- L: shown in that lecture.
- PS: used in a homework solution.
- Text: textbook only, not in lectures or solutions. Lowest priority.

**Assumptions.** The final's sheet will look like the Midterm 2 sheet, which contains the whole Midterm 1 sheet plus more. Nothing in Sections 1–3 is on either sheet. Filters are causal unless a problem says otherwise; this is the course's standing assumption [L4].

**Notation.** $\langle n \rangle_N$ is n modulo N, which the textbook writes with double parentheses. $W_N = e^{-j2\pi/N}$. M is the FIR order, so the length is $M + 1$. $\arg$ is the continuous (unwrapped) phase.

**Contents**

0. What the sheet already gives you
1. Problem 1: Midterm 1 material
2. Problem 2: Midterm 2 material
3. Problem 3: contextual topics
4. Math properties to know
5. Textbook chapters to study
6. Traps in the official solutions and slides

---

## 0. What the sheet already gives you

Don't spend memory on these. They are on the Midterm 2 sheet.

- Unit step and unit impulse; Euler forms of $e^{j\omega n}$, $\cos(\omega n)$ and $\sin(\omega n)$.
- DTFT and inverse DTFT; the convolution sum; the finite (FSF) and infinite (ISF) geometric sums.
- DTFT properties: time shift, frequency shift, conjugation, time reversal, convolution.
- DTFT pairs: complex exponential (impulse train), shifted impulse, length-N rectangle (Dirichlet kernel), ideal-lowpass sinc.
- z-transform definition; properties: shift, time reversal, conjugation, convolution; the pair $a^n u[n] \longleftrightarrow 1/(1 - a z^{-1})$ with $\vert z \vert \gt \vert a \vert$.
- Recursive and non-recursive difference equations; the FIR and IIR definitions.
- Midterm 2 additions: generalized linear phase Types I–IV (length and symmetry only), the bilinear transformation, the alternation theorem with Chebyshev polynomials, the N-point signal, the N-point DFT and inverse DFT, and downsampling by M.

Two details about the sheet:

- Its recursive difference equation puts the feedback terms on the right with a plus sign, so the system function has a minus sign in the denominator. The textbook's convention, and the PSM model in Section 3.3, have the opposite sign. See Section 1.2.
- The Midterm 1 sheet had a typo in the complex-exponential pair. The correct pair, as printed on the Midterm 2 sheet, is $e^{j\omega_0 n} \longleftrightarrow 2\pi \sum_{k=-\infty}^{\infty} \delta(\omega - \omega_0 - 2\pi k)$.

---

## 1. Problem 1: Midterm 1 material (Lectures 1–9)

### 1.0 Review first

These came up on Midterm 1, and again in Problem 1 of Midterm 2:

- Output of a filter for $e^{j\omega_0 n}$, $(-1)^n$, a sinusoid, a step, or an input given by its z-transform. Section 1.1.
- A recursive difference equation for an FIR filter, and filters that need a given number of multiplications per output. Section 1.2.
- Pole-zero plot and ROC from a difference equation or an impulse response. Section 1.2.
- An FIR impulse response with a given constant group delay; phase delay versus group delay. Section 1.3.
- Zeros on the unit circle that wipe out input sinusoids. Section 1.4.

### 1.1 LTI systems and the DTFT (Ch. 2)

**Eigenfunction response** [L1, L2, MT1 2A, MT2 1C, PS01 2.62]

$$
x[n] = z_0^n \quad \Longrightarrow \quad y[n] = H(z_0) z_0^n \qquad \text{only if } z_0 \text{ is in the ROC of } H(z)
$$

With $z_0 = e^{j\omega_0}$ this reads $y[n] = H(e^{j\omega_0}) e^{j\omega_0 n}$. For $\omega_0 = \pi$ the input is $(-1)^n$. LTI systems preserve frequency [L1].

**Gain and phase delay** [L2, L6]

$$
H(e^{j\omega_0}) e^{j\omega_0 n} = \left\vert H(e^{j\omega_0}) \right\vert e^{j\omega_0 (n - \tau_p(\omega_0))} \qquad \tau_p(\omega_0) = -\frac{\arg H(e^{j\omega_0})}{\omega_0}
$$

The magnitude is the gain at $\omega_0$, and the phase delay, which may be fractional, is the delay at $\omega_0$.

**Sinusoid through a system with real h[n]** [PS02 2.41, PS03 3.30c, MT1 2D]

$$
A\cos(\omega_0 n + \phi) \quad \longrightarrow \quad A \left\vert H(e^{j\omega_0}) \right\vert \cos\left(\omega_0 n + \phi + \arg H(e^{j\omega_0})\right)
$$

The same holds with sine in place of cosine. If $h[n]$ is complex, $H(e^{-j\omega_0}) \ne H^{\ast}(e^{j\omega_0})$ and this shortcut fails. Instead, split the cosine into two exponentials and evaluate $H$ at $+\omega_0$ and at $-\omega_0$ separately [PS01 2.62].

**Shifts add under convolution** [L1]

$$
y[n] = x[n] \ast h[n] \quad \Longrightarrow \quad x[n - n_1] \ast h[n - n_2] = y[n - n_1 - n_2]
$$

For example, $x[n-3] \ast h[n+3] = y[n]$.

**Step response** [PS01 2.29, PS02 2.45]

$$
s[n] = \sum_{k=-\infty}^{n} h[k] \qquad h[n] = s[n] - s[n-1] \qquad u[n] - u[n-1] = \delta[n]
$$

**Cascade and parallel** [PS01 2.30, PS02 2.37, PS06 5.46]

$$
\text{cascade: } h[n] = h_1[n] \ast h_2[n] \quad H = H_1 H_2 \qquad \text{parallel: } h[n] = h_1[n] + h_2[n] \quad H = H_1 + H_2
$$

**Support of a convolution** [PS09 8.30]. If $x[n]$ is nonzero only on $N_{1x} \le n \le N_{2x}$ and $h[n]$ only on $N_{1h} \le n \le N_{2h}$, then $y[n]$ is nonzero only on $N_{1x} + N_{1h} \le n \le N_{2x} + N_{2h}$. Its length is $L_x + L_h - 1$.

**Ideal filters with gain and delay** [PS02 2.37, PS02 2.45, MT1 2D]

$$
G \frac{\sin\left(\omega_c (n - n_d)\right)}{\pi (n - n_d)} \longleftrightarrow G e^{-j\omega n_d} \text{ for } \vert\omega\vert \lt \omega_c \text{ and } 0 \text{ for } \omega_c \lt \vert\omega\vert \le \pi
$$

$$
h_{lp}[0] = \frac{\omega_c}{\pi} \qquad h_{bp}[n] = \frac{\sin(\omega_b n)}{\pi n} - \frac{\sin(\omega_a n)}{\pi n} \qquad h_{hp}[n] = \delta[n] - \frac{\sin(\omega_c n)}{\pi n}
$$

The bandpass passes $\omega_a \lt \vert\omega\vert \lt \omega_b$. The highpass passes $\vert\omega\vert \gt \omega_c$. If the cutoff in a sinc is above $\pi$, see Section 6.

**Fractional delay** [L6]. Every $x[n]$ has a bandlimited continuous-time envelope $x_e(t)$ with $X_e(j\Omega) = X(e^{j\Omega})$ for $\vert\Omega\vert \lt \pi$ and 0 outside. Delaying $x[n]$ by a real $t_0$ means sampling $x_e(t - t_0)$ at the integers:

$$
x_{t_0}[n] = x_e(n - t_0) \longleftrightarrow X(e^{j\omega}) e^{-j\omega t_0} \text{ for } \vert\omega\vert \lt \pi \qquad \delta[n] \longrightarrow \frac{\sin\left(\pi(n - t_0)\right)}{\pi(n - t_0)}
$$

The magnitude is unchanged and the phase loses a linear term $\omega t_0$.

**First difference** [MT1 Problem 2, PS02 2.45]

$$
H(e^{j\omega}) = 1 - e^{-j\omega} = 2j e^{-j\omega/2} \sin(\omega/2) \qquad \left\vert H(e^{j\omega}) \right\vert = 2 \left\vert \sin(\omega/2) \right\vert
$$

**Half-angle factoring** [L2, MT1 Problem 2, PS05 5.37, PS08 8.6, PS09 8.27, PS10 P3]. Lecture 2 calls this the "cute trick to remember".

$$
1 - e^{-j\omega N} = 2j e^{-j\omega N/2} \sin(\omega N/2)
$$

$$
\sum_{n=0}^{N-1} e^{j\omega_0 n} e^{-j\omega n} = e^{-j(\omega - \omega_0)(N-1)/2} \frac{\sin\left((\omega - \omega_0)N/2\right)}{\sin\left((\omega - \omega_0)/2\right)}
$$

The second line is the sheet's rectangle pair shifted in frequency. At $\omega = \omega_0$ it equals N.

**Spot values of the DTFT** [PS04 2.55, PS05 5.37, MT1 Problem 3]

$$
X(e^{j0}) = \sum_{n} x[n] \qquad X(e^{j\pi}) = \sum_{n} (-1)^n x[n] \qquad \int_{-\pi}^{\pi} X(e^{j\omega}) d\omega = 2\pi x[0]
$$

**Parseval** [PS05 5.37, Text 2.9.5]

$$
\sum_{n=-\infty}^{\infty} \vert x[n] \vert^2 = \frac{1}{2\pi} \int_{-\pi}^{\pi} \left\vert X(e^{j\omega}) \right\vert^2 d\omega
$$

**Windowing theorem and differentiation in frequency** [L2, L19, Text 2.9.4]. The first is how a window smears a spectrum in the TDFT.

$$
x[n] w[n] \longleftrightarrow \frac{1}{2\pi} \int_{-\pi}^{\pi} X(e^{j\theta}) W(e^{j(\omega - \theta)}) d\theta \qquad n x[n] \longleftrightarrow j \frac{dX(e^{j\omega})}{d\omega}
$$

**Magnitude and phase of the first-order DTFT** [PS02 2.32], for real $\vert a \vert \lt 1$:

$$
\left\vert \frac{1}{1 - a e^{-j\omega}} \right\vert = \frac{1}{\sqrt{1 - 2a\cos\omega + a^2}} \qquad \arg \frac{1}{1 - a e^{-j\omega}} = -\arctan\left(\frac{a\sin\omega}{1 - a\cos\omega}\right)
$$

### 1.2 z-transform, difference equations and cost (Ch. 3, 5.2, 6.1)

**Pairs** [L3, PS03 3.21, PS03 3.30, PS04 3.44c, MT1 1B, MT2 1B; the last two are Text Table 3.1]

$$
\delta[n] \longleftrightarrow 1 \quad \text{all } z \qquad u[n] \longleftrightarrow \frac{1}{1 - z^{-1}} \quad \vert z \vert \gt 1
$$

$$
x[n] = -a^n u[-n-1] \longleftrightarrow \frac{1}{1 - a z^{-1}} \qquad \vert z \vert \lt \vert a \vert
$$

$$
a^n \left(u[n] - u[n-N]\right) \longleftrightarrow \frac{1 - a^N z^{-N}}{1 - a z^{-1}} \qquad \vert z \vert \gt 0
$$

$$
r^n \cos(\omega_0 n) u[n] \longleftrightarrow \frac{1 - r\cos(\omega_0) z^{-1}}{1 - 2r\cos(\omega_0) z^{-1} + r^2 z^{-2}} \qquad \vert z \vert \gt r
$$

$$
n a^n u[n] \longleftrightarrow \frac{a z^{-1}}{\left(1 - a z^{-1}\right)^2} \qquad \vert z \vert \gt \vert a \vert
$$

$$
r^n \sin(\omega_0 n) u[n] \longleftrightarrow \frac{r\sin(\omega_0) z^{-1}}{1 - 2r\cos(\omega_0) z^{-1} + r^2 z^{-2}} \qquad \vert z \vert \gt r
$$

**Multiplication by an exponential** [PS05 5.25b, PS09 8.34, Text 3.4.3]

$$
z_0^n x[n] \longleftrightarrow X(z/z_0) \qquad \text{the ROC scales by } \vert z_0 \vert
$$

- $(-1)^n x[n] \longleftrightarrow X(-z)$: every pole and zero is reflected through the origin.
- $e^{j\omega_0 n} x[n] \longleftrightarrow X(e^{-j\omega_0} z)$: every pole and zero rotates by $\omega_0$.
- $r^{-n} x[n] \longleftrightarrow X(rz)$: this is how you sample X(z) on a circle of radius r.

**Differentiation, reversal with shift, initial value** [Text 3.4.4, PS03 3.37, PS04 3.44]

$$
n x[n] \longleftrightarrow -z \frac{dX(z)}{dz} \qquad x[-n + n_0] \longleftrightarrow z^{-n_0} X(z^{-1}) \qquad x[0] = \lim_{z \to \infty} X(z) \text{ for causal } x[n]
$$

**Pole and zero bookkeeping** [L3]. Cancel common factors first. Then the number of poles equals the number of zeros, once you count those at $z = 0$ and $z = \infty$. For example, $\frac{1}{(1 + z^{-2}/4)(1 - z^{-1}/8)} = \frac{z^3}{(z^2 + 1/4)(z - 1/8)}$ has 3 zeros at the origin and poles at $\pm j/2$ and $1/8$.

**System function from the sheet's difference equation** [L5, MT1 1A, MT1 1B, MT2 1A, PS03 3.21]

$$
y[n] = \sum_{k=1}^{N} a_k y[n-k] + \sum_{m=0}^{M} b_m x[n-m] \quad \Longrightarrow \quad H(z) = \frac{\sum_{m=0}^{M} b_m z^{-m}}{1 - \sum_{k=1}^{N} a_k z^{-k}}
$$

The textbook writes $\sum_{k=0}^{N} a_k y[n-k] = \sum_{m=0}^{M} b_m x[n-m]$, which gives $H(z) = \sum b_m z^{-m} / \sum a_k z^{-k}$. Watch the sign of the feedback coefficients.

**Impulse response straight from the difference equation** [L5, PS04 3.44]. Put $x[n] = \delta[n]$ into the sheet's form and use $h[n] = 0$ for $n \lt 0$:

$$
h[0] = b_0 \qquad h[1] = a_1 b_0 + b_1 \qquad h[n] = \sum_{k=1}^{N} a_k h[n-k] + b_n \quad \text{with } b_n = 0 \text{ for } n \gt M
$$

**Counting multiplications** [L4, L5, MT1 1A, MT2 1B]

- The general recursive equation above costs at most $N + M + 1$ multiplications per output. Coefficients equal to 0 or 1 or $-1$ cost nothing, so count only the other stored coefficients. Lecture 5's $y[n] = -\tfrac{1}{16} y[n-2] + x[n] - \tfrac{1}{2} x[n-1]$ costs 2.
- An N-point FIR filter in direct (non-recursive) form costs at most N multiplications and $N - 1$ additions per output.
- Every FIR filter has infinitely many recursive equations. Multiply $H(z)$ by a "fake" pole-zero pair $\frac{1 - \alpha z^{-1}}{1 - \alpha z^{-1}}$ and cross-multiply [L4].

**First-order IIR with two multiplications** [MT1 1A]

$$
y[n] = a y[n-1] + b x[n] \quad \Longrightarrow \quad H(z) = \frac{b}{1 - a z^{-1}} \quad \Longrightarrow \quad h[n] = b a^n u[n]
$$

**Recursive form of a geometric FIR filter** [L4, MT1 1B, MT2 1B]

$$
H(z) = \sum_{n=0}^{N-1} a^n z^{-n} = \frac{1 - a^N z^{-N}}{1 - a z^{-1}} \quad \Longrightarrow \quad y[n] = a y[n-1] + x[n] - a^N x[n-N]
$$

This costs 2 multiplications per output, by $a$ and by $a^N$, however long the filter is. With $a = 1$ it costs none: $y[n] = y[n-1] + x[n] - x[n-N]$. It works because a zero cancels the pole at $z = a$, which assumes exact arithmetic. Lecture 4's example: $h[n] = (1/2)^n$ for $0 \le n \le 3$ gives $y[n] = \tfrac{1}{2} y[n-1] + x[n] - \tfrac{1}{16} x[n-4]$.

**Conjugate pair** [L5, PS05 5.28, PS04 3.44c]

$$
\left(1 - r e^{j\theta} z^{-1}\right)\left(1 - r e^{-j\theta} z^{-1}\right) = 1 - 2r\cos(\theta) z^{-1} + r^2 z^{-2}
$$

**Partial fractions** [L5, PS03 3.21d, PS03 3.21f, PS03 3.30a]

$$
X(z) = \sum_{r=0}^{M-N} B_r z^{-r} + \sum_{k=1}^{N} \frac{A_k}{1 - d_k z^{-1}} \qquad A_k = \left(1 - d_k z^{-1}\right) X(z) \Big\vert_{z = d_k}
$$

The polynomial part exists only when $M \ge N$; get it by long division in $z^{-1}$. Each fraction inverts to $A_k d_k^n u[n]$ if the ROC is outside $\vert d_k \vert$, or to $-A_k d_k^n u[-n-1]$ if the ROC is inside. Repeated poles are not needed for EC516 exams [L5].

**Zeros of rectangles** [L3, MT1 1D, MT1 3a]

$$
1 - z^{-N} = 0 \iff z = e^{j2\pi k/N} \qquad k = 0, 1, \ldots, N-1
$$

- $u[n] - u[n-N]$ has zeros at $e^{j2\pi k/N}$ for $k = 1, \ldots, N-1$, because the zero at $z = 1$ cancels the pole. It also has $N - 1$ poles at $z = 0$.
- $(-1)^n \left(u[n] - u[n-N]\right) \longleftrightarrow \frac{1 - (-1)^N z^{-N}}{1 + z^{-1}}$ has the same zeros reflected through the origin, so here the zero at $z = -1$ is the one that cancels.

### 1.3 Phase, group delay and linear phase (Ch. 5.1, 5.7)

**Group delay and phase delay** [L6, L7, L8, MT1 1C, MT2 1D, PS04 5.63, PS06 5.19, PS07]

$$
\tau_g(\omega) = -\frac{d}{d\omega} \arg H(e^{j\omega}) \qquad \tau_p(\omega) = -\frac{\arg H(e^{j\omega})}{\omega}
$$

- Linear phase, $\arg H = -\alpha\omega$, delays every frequency by the same α. If also $\vert H \vert = 1$, the output is just the input delayed by α, fractionally if needed [L6, L7].
- A phase line that does not pass through the origin, $-\alpha\omega + \beta$ for $\omega \gt 0$ and $-\alpha\omega - \beta$ for $\omega \lt 0$, gives constant group delay α but a phase delay $\alpha - \beta/\omega$ that varies [L7]. Constant group delay is the more flexible design target.
- Where the amplitude is 0, the phase is irrelevant, so take the group delay there to be the same constant [L8].

**Narrowband input** [PS04 5.63]. For $x[n] = s[n] \cos(\omega_0 n)$ with a slowly varying envelope $s[n]$:

$$
y[n] \approx \left\vert H(e^{j\omega_0}) \right\vert s\left[n - \tau_g(\omega_0)\right] \cos\left(\omega_0 \left(n - \tau_p(\omega_0)\right)\right)
$$

The group delay delays the envelope, and the phase delay delays the carrier.

**Delay of a linear-phase FIR filter** [L7, L8, MT1 1C, PS06 5.19]. Constant group delay comes from FIR filters that are even or odd about their midpoint:

$$
h[n] = \pm h[M - n] \quad \Longrightarrow \quad \tau_g = \frac{M}{2} = \frac{N - 1}{2}
$$

If the support is $n_1 \le n \le n_2$ instead of starting at 0, the group delay is the center of symmetry, $(n_1 + n_2)/2$.

**Generalized linear phase form** [L8, PS06 5.57, PS06 5.46]

$$
H(e^{j\omega}) = A(e^{j\omega}) e^{-j\alpha\omega + j\beta} \qquad \alpha = \frac{M}{2} \qquad \beta = 0 \text{ if symmetric} \qquad \beta = \frac{\pi}{2} \text{ if antisymmetric}
$$

$A(e^{j\omega})$ is real but can change sign. Each sign change adds a jump of $\pi$ to the phase and leaves the group delay alone [L8, PS04 2.55c].

**Amplitude functions** [L8, PS06 5.57]

Type I, M even, symmetric:

$$
A(e^{j\omega}) = \sum_{k=0}^{M/2} a[k] \cos(\omega k) \qquad a[0] = h[M/2] \qquad a[k] = 2h[M/2 - k]
$$

Type II, M odd, symmetric:

$$
A(e^{j\omega}) = \sum_{k=1}^{(M+1)/2} b[k] \cos\left(\omega \left(k - \tfrac{1}{2}\right)\right) \qquad b[k] = 2h\left[\tfrac{M+1}{2} - k\right]
$$

Type III, M even, antisymmetric:

$$
A(e^{j\omega}) = \sum_{k=1}^{M/2} c[k] \sin(\omega k) \qquad c[k] = 2h[M/2 - k]
$$

Type IV, M odd, antisymmetric:

$$
A(e^{j\omega}) = \sum_{k=1}^{(M+1)/2} d[k] \sin\left(\omega \left(k - \tfrac{1}{2}\right)\right) \qquad d[k] = 2h\left[\tfrac{M+1}{2} - k\right]
$$

Small cases from lectures and solutions: a 3-point symmetric filter has $H(e^{j\omega}) = e^{-j\omega} \left(h[1] + 2h[0]\cos\omega\right)$ [L12, PS07]. A 4-point symmetric $[a, b, b, a]$ has $H(e^{j\omega}) = e^{-j3\omega/2} \left(2a\cos(3\omega/2) + 2b\cos(\omega/2)\right)$ [L8]. The 3-point antisymmetric $h[n] = \frac{1}{\sqrt{2}} \left(\delta[n] - \delta[n-2]\right)$ has $H(e^{j\omega}) = j\sqrt{2} e^{-j\omega} \sin\omega$ [PS05 5.37].

**Symmetry in the z-domain and forced zeros** [MT2 3B, PS05 5.37, PS05 5.58, Text 5.7.3]

$$
h[n] = \pm h[M - n] \iff H(z) = \pm z^{-M} H(z^{-1})
$$

Setting $z = 1$ and $z = -1$ gives the zeros that every filter of a type must have:

- Type I: no forced zeros.
- Type II: $H(-1) = 0$, so $H(e^{j\pi}) = 0$.
- Type III: $H(1) = H(-1) = 0$, so $H(e^{j0}) = H(e^{j\pi}) = 0$.
- Type IV: $H(1) = 0$, so $H(e^{j0}) = 0$.

Zeros also come in groups. If $z_0$ is a zero, so is $1/z_0$; for real $h[n]$, so are $z_0^{\ast}$ and $1/z_0^{\ast}$.

**Cascade of generalized linear phase filters** [PS06 5.46]

$$
H_1(e^{j\omega}) H_2(e^{j\omega}) = A_1 A_2 e^{-j\omega (M_1 + M_2)/2} e^{j(\beta_1 + \beta_2)}
$$

Orders add, so the length is $M_1 + M_2 + 1$. Delays add. Two antisymmetric filters give a symmetric one, because $e^{j\pi} = -1$ is absorbed into the real amplitude.

### 1.4 Pole-zero geometry and what a rational filter can do (Ch. 5.3)

**Magnitude from the pole-zero plot** [L8, L9, PS05 5.28c, MT1 3b]

$$
H(z) = b_0 \frac{\prod_{k} \left(1 - c_k z^{-1}\right)}{\prod_{k} \left(1 - d_k z^{-1}\right)} \quad \Longrightarrow \quad \left\vert H(e^{j\omega}) \right\vert = \vert b_0 \vert \frac{\prod_{k} \left\vert e^{j\omega} - c_k \right\vert}{\prod_{k} \left\vert e^{j\omega} - d_k \right\vert}
$$

- A zero makes a valley at its angle, deeper as the zero nears the unit circle; a zero on the circle makes an exact null. A pole makes a peak, taller and narrower as it nears the circle [L9].
- Poles and zeros at the origin do not change the shape of the magnitude [L9].
- $1 - a z^{-1}$ with $0 \lt a \lt 1$ is highpass, valley at $\omega = 0$ [L8, L9]. $\frac{1}{1 - a z^{-1}}$ is lowpass for $0 \lt a \lt 1$ and highpass for $a \lt 0$ [L9].
- A filter with finitely many poles and zeros has a magnitude that wiggles between peaks and valleys. It cannot be exactly flat, or a straight line, over any band, so an ideal lowpass is not rational and has no bound on multiplications per output [L5, L9]. The one exception is an all-pass filter, flat over the whole band [L10].
- Flatness over a band and steep transitions are the costly behaviors [L5].

---

## 2. Problem 2: Midterm 2 material (Lectures 10–18)

### 2.0 Review first

These came up on Midterm 2:

- A 5-point signal that is not a 4-point signal; the N-point DFT of a rectangle; a circular shift from a DFT phase factor; sums of roots of unity. Section 2.4.
- The maximum number of alternations for an optimal Type I lowpass. Section 2.2.
- How $H(e^{j(\omega - \pi)})$ changes the type and turns lowpass into highpass. Section 4.6.
- MT1-style parts (pole-zero and ROC, recursive FIR, eigenfunction response, group delay). Section 1.

Taught but not yet tested, so likely candidates: all-pass design, Butterworth design through the bilinear transformation, the FFT butterfly, and circular convolution with wraparound.

### 2.1 All-pass filters and real coefficients (Ch. 5.5–5.6)

**First-order all-pass** [L10, L11, PS02 2.41, PS05 5.28c]

$$
H_{ap}(z) = \frac{z^{-1} - a^{\ast}}{1 - a z^{-1}} \qquad \left\vert H_{ap}(e^{j\omega}) \right\vert = 1 \qquad \text{pole at } a \text{ and zero at } 1/a^{\ast}
$$

$$
y[n] = a y[n-1] + x[n-1] - a^{\ast} x[n]
$$

- Why the magnitude is 1: on the unit circle the numerator is $e^{-j\omega}$ times the conjugate of the denominator, and $\vert r / r^{\ast} \vert = 1$ [L10].
- A complex $a$ gives complex coefficients, so it is not a real filter [L11].
- The trivial all-pass is $h[n] = a\delta[n]$. All-pass filters with a pole away from the origin are IIR, so they cannot have generalized linear phase [L10].

**Real-coefficient all-pass** [L11]. Pair each complex pole with its conjugate:

$$
\frac{(z^{-1} - a^{\ast})(z^{-1} - a)}{(1 - a z^{-1})(1 - a^{\ast} z^{-1})} = \frac{z^{-2} - 2\mathrm{Re}(a) z^{-1} + \vert a \vert^2}{\vert a \vert^2 z^{-2} - 2\mathrm{Re}(a) z^{-1} + 1}
$$

The general real all-pass is a product of such pairs and real first-order sections $\frac{z^{-1} - b_k}{1 - b_k z^{-1}}$. Poles and zeros sit in conjugate-reciprocal pairs.

**Real filters** [L11]. These four statements are equivalent: $h[n]$ is real; $H(z) = H^{\ast}(z^{\ast})$; poles and zeros come in conjugate pairs; the stored coefficients of the difference equation are real.

**Minimum phase** [PS11 P3, Text 5.6]

$$
H(z) = H_{\min}(z) H_{ap}(z)
$$

To build $H_{\min}$, move every zero $c$ outside the unit circle to $1/c^{\ast}$; the all-pass factor keeps the magnitude response unchanged. Minimum phase means all poles and zeros inside the unit circle. Maximum phase means all of them outside.

**FIR or IIR?** [L11, IIR deck]

- Need constant group delay (for example images): use an FIR filter with generalized linear phase. IIR filters cannot give constant group delay.
- Phase doesn't matter (for example audio): an IIR filter usually costs less for the same magnitude specs, because poles achieve steepness with fewer coefficients than zeros.

### 2.2 Specifications and optimal (minimax) FIR design (Ch. 7.1, 7.7)

**Lowpass specs** [L11, L12]. Passband $[0, \omega_p]$ within $1 \pm \delta_p$; stopband $[\omega_s, \pi]$ within $\delta_s$; the transition band $\omega_s - \omega_p$ is "don't care". Parks–McClellan, minimax, Chebyshev and equiripple design are the same thing [L11].

**Type I amplitude as a polynomial in cos ω** [L12, L13, L14, PS07, MT2 2B]. For length $2L + 1$:

$$
H(e^{j\omega}) = R(\omega) e^{-jL\omega} \qquad R(\omega) = h[L] + 2\sum_{k=1}^{L} h[L-k] \cos(k\omega) = \sum_{k=0}^{L} d_k \cos^k\omega = P(\cos\omega)
$$

$R(\omega)$ is real and may be negative, so the stopband requirement on $R$ is $-\delta_s \le R \le \delta_s$ [L12]. The sheet's Chebyshev relation turns each $\cos(k\omega)$ into a degree-k polynomial in $\cos\omega$. The first few, from the sheet's recursion:

$$
\Gamma_2(x) = 2x^2 - 1 \qquad \Gamma_3(x) = 4x^3 - 3x \qquad \Gamma_4(x) = 8x^4 - 8x^2 + 1
$$

**Weighted error and ripple** [L13, L14, PS07]

$$
E(x) = W(x) \left[ D(x) - P(x) \right] \qquad \Vert E \Vert = \max_{x \in I_C} \vert E(x) \vert \qquad I_C = [-1, \cos\omega_s] \cup [\cos\omega_p, 1]
$$

For unequal ripples $\delta_s = \alpha \delta_p$, use $W = 1$ in the passband and $W = 1/\alpha$ in the stopband [L13].

**Alternation counts** [L13, MT2 2B]

- At least $L + 2$ alternations; this is the theorem on the sheet.
- Candidates: the $L - 1$ interior extrema of $P$ plus the 4 band edges $-1$, $\cos\omega_s$, $\cos\omega_p$ and $1$, so $L + 3$ candidates [L13].
- At most $L + 3$ alternations for a Type I lowpass: $\omega = 0$ and $\omega = \pi$ are always extrema, and both band edges $\omega_p$ and $\omega_s$ are always alternation points. The $L + 3$ case is called extraripple.

**Lecture 13's toy example.** Length 1, so $L = 0$; $\omega_p = \pi/6$, $\omega_s = \pi/3$, $\delta_p = \delta_s$. $P(x) = a$ is a constant, so only the edges $x = 0.5$ and $x = \sqrt{3}/2$ matter: $a = 0.5$ gives errors $-0.5$ and $+0.5$, so $\delta = 0.5$.

**Solving for the equiripple filter by hand** [PS07]

Map the bands with $x = \cos\omega$, which reverses their order: the passband $[0, \omega_p]$ becomes $[\cos\omega_p, 1]$ and the stopband $[\omega_s, \pi]$ becomes $[-1, \cos\omega_s]$. Pick $L + 2$ candidate points $x_i$, band edges first, and solve the $L + 2$ linear equations below for the $L + 1$ coefficients and $\delta$. Then check that $\vert E(x) \vert \le \delta$ everywhere.

$$
D(x_i) - P(x_i) = (-1)^{i+1} \delta \qquad i = 1, \ldots, L + 2
$$

**Estimating the order** [L14]

$$
N \approx \frac{-10\log_{10}(\delta_p \delta_s) - 13}{2.324 \Delta\omega} \qquad \Delta\omega = \omega_s - \omega_p
$$

The slide calls this the estimated order; the textbook's version of the same formula gives the order M, so the length is $M + 1$.

### 2.3 IIR design with the bilinear transformation (Ch. 7.2.2, 7.3)

**What the substitution does** [L14]. The sheet gives only $H(z) = H_B\left(\frac{1 - z^{-1}}{1 + z^{-1}}\right)$, the $T_d = 2$ convention. On the unit circle:

$$
H(e^{j\omega}) = H_B\left(j\tan(\omega/2)\right) \qquad H(e^{j0}) = H_B(j0) \qquad H(e^{j\pi}) = H_B(j\infty)
$$

$$
z = \frac{1 + s}{1 - s} \qquad \Omega = \tan\left(\frac{\omega}{2}\right) \qquad \omega = 2\arctan(\Omega)
$$

- The left half of the s-plane maps inside the unit circle, so stability is kept. The $j\Omega$ axis maps onto the unit circle, and $\Omega = \infty$ maps to $\omega = \pi$.
- For a general $T_d$: $s = \frac{2}{T_d} \frac{1 - z^{-1}}{1 + z^{-1}}$ and $\Omega = \frac{2}{T_d} \tan(\omega/2)$.

**Design procedure** [L14]

1. Translate: keep $\delta_p$ and $\delta_s$, and move the edges to $\tan(\omega_p/2)$ and $\tan(\omega_s/2)$.
2. Solve for the analog Butterworth filter: the order N and cutoff $\omega_c$.
3. Apply the bilinear transformation to $H_B(s)$, then read off the difference equation.

**Butterworth solve step** [L14]

$$
\left\vert H_B(j\Omega) \right\vert^2 = \frac{1}{1 + (\Omega/\omega_c)^{2N}}
$$

$$
\left(\frac{\tan(\omega_p/2)}{\omega_c}\right)^{2N} = \frac{1}{(1 - \delta_p)^2} - 1 \qquad \left(\frac{\tan(\omega_s/2)}{\omega_c}\right)^{2N} = \frac{1}{\delta_s^2} - 1
$$

Divide one equation by the other to eliminate $\omega_c$, and round N up:

$$
N = \left\lceil \frac{\log\left( (1/\delta_s^2 - 1) / (1/(1 - \delta_p)^2 - 1) \right)}{2\log\left(\tan(\omega_s/2) / \tan(\omega_p/2)\right)} \right\rceil
$$

Then get $\omega_c$ from either equation. Using the passband one meets the passband exactly and beats the stopband spec.

**Butterworth apply step** [L14]

$$
H_B(s) = \frac{\omega_c^N}{(s - s_0)(s - s_1) \cdots (s - s_{N-1})} \qquad s_k = \omega_c e^{j\pi(2k + N + 1)/(2N)} \qquad k = 0, 1, \ldots, N-1
$$

The poles are equally spaced on the left half of the circle of radius $\omega_c$. The slide writes the numerator as $(-\omega_c)^N$; see Section 6. All N zeros of $H_B$ are at $s = \infty$, so the digital filter has N zeros at $z = -1$.

### 2.4 DFT (Ch. 8)

**The DFT samples the DTFT** [L15, PS08 8.6, PS09 8.27, PS09 8.33]

$$
X[k] = \sum_{n=0}^{N-1} x[n] W_N^{kn} \qquad x[n] = \frac{1}{N} \sum_{k=0}^{N-1} X[k] W_N^{-kn} \qquad W_N = e^{-j2\pi/N}
$$

$$
X[k] = X(e^{j\omega}) \Big\vert_{\omega = 2\pi k/N} = X(z) \Big\vert_{z = e^{j2\pi k/N}} \qquad \text{for an N-point } x[n]
$$

Lecture 15's picture: the N-point DFT is the first period of the samples $X(e^{j2\pi k/N})$, and the signal behind those samples is $x[n]$ repeated every N.

**Sampling the DTFT aliases in time** [L15, L16, PS08 8.7, PS08 8.8, PS08 8.32, PS09 8.30]. Sampling a spectrum every $\Delta = 2\pi/N$ repeats the signal every N; overlap is time-domain aliasing. For an $x[n]$ of any length, the N-point inverse DFT of the samples $X(e^{j2\pi k/N})$ is

$$
\tilde{x}[n] = \sum_{r=-\infty}^{\infty} x[n + rN] \qquad 0 \le n \le N - 1
$$

So the samples determine $x[n]$ only if its length is at most N. Zero-padding to $N \gt P$ only samples the same DTFT more densely [PS08 8.32a, L16].

- Infinitely long example [L16]: $h[n] = (1/2)^n u[n]$ with $N = 3$ wraps to $g[n] = [8/7, 4/7, 2/7]$, whose 3-point DFT is exactly $H(e^{j2\pi k/3}) = 1/(1 - \tfrac{1}{2} e^{-j2\pi k/3})$. In general $a^n u[n]$ wraps to $a^n/(1 - a^N)$ for $0 \le n \le N-1$ [PS08 8.8].
- A long N-point DFT is how you plot a filter's frequency response, IIR or FIR. The 50-point and 100-point DFTs of a 50-point signal hold the same information; the second is just a denser plot [L16].

**Circular shift, flip and modulation** [L15, MT2 2D, PS08 8.10]

$$
x[\langle n - m \rangle_N] \longleftrightarrow W_N^{km} X[k] = e^{-j2\pi km/N} X[k] \qquad x[\langle -n \rangle_N] \longleftrightarrow X[\langle -k \rangle_N]
$$

$$
e^{j2\pi k_0 n/N} x[n] \longleftrightarrow X[\langle k - k_0 \rangle_N]
$$

**Circular convolution** [L16, PS09 8.30]

$$
x_1[n] \circledast_N x_2[n] = \sum_{m=0}^{N-1} x_1[m] x_2[\langle n - m \rangle_N] \longleftrightarrow X_1[k] X_2[k]
$$

$$
x_1[n] x_2[n] \longleftrightarrow \frac{1}{N} X_1[k] \circledast_N X_2[k]
$$

$$
x_1[n] \circledast_N x_2[n] = \sum_{r=-\infty}^{\infty} y[n + rN] \qquad y[n] = x_1[n] \ast x_2[n] \qquad 0 \le n \le N - 1
$$

With lengths L and P, the product of N-point DFTs gives the linear convolution when $N \ge L + P - 1$ [PS09 8.30c]. Lecture 16's example: a 300-point and a 100-point signal need $N \ge 399$. For smaller N, the product is the DFT of $y[n]$ with its extra points wrapped around and added to the first N points.

**Pairs worth memorizing** [MT2 2C, MT2 3A, PS08 8.6c, PS09 8.27, PS09 8.33], for $0 \le m \le N-1$ and $0 \le k_0 \le N-1$:

$$
\delta[n] \longleftrightarrow 1 \qquad \delta[n - m] \longleftrightarrow W_N^{km} \qquad 1 \longleftrightarrow N\delta[k] \qquad e^{j2\pi k_0 n/N} \longleftrightarrow N\delta[k - k_0]
$$

Here 1 means the all-ones N-point signal, $u[n] - u[n-N]$.

**Back from the DFT to the DTFT** [PS09 8.27, PS09 8.33]

$$
X(e^{j\omega}) = \frac{1}{N} \sum_{k=0}^{N-1} X[k] \frac{1 - e^{-j\omega N}}{1 - e^{-j(\omega - 2\pi k/N)}}
$$

**Sampling X(z) off the unit circle** [PS09 8.34]

$$
X(z) \Big\vert_{z = r e^{j2\pi k/N}} = \mathrm{DFT} \left\lbrace r^{-n} x[n] \right\rbrace
$$

A plus sign in the exponent, as in $\sum_n x[n] e^{+j2\pi kn/N}$, gives the DFT of the index-reversed sequence $x[\langle -n \rangle_N]$.

**Parseval, symmetry and duality for the DFT** [Text 8.6]

$$
\sum_{n=0}^{N-1} \vert x[n] \vert^2 = \frac{1}{N} \sum_{k=0}^{N-1} \vert X[k] \vert^2
$$

$$
x[n] \text{ real} \Longrightarrow X[k] = X^{\ast}[\langle -k \rangle_N] \qquad x^{\ast}[n] \longleftrightarrow X^{\ast}[\langle -k \rangle_N] \qquad X[n] \longleftrightarrow N x[\langle -k \rangle_N]
$$

### 2.5 FFT and downsampling (Ch. 9.2, 4.6)

**Cost** [L16, L17, L18]. The direct N-point DFT takes about $N^2$ multiplications. $W_N$ has only N distinct values, and for $N = 2^{\nu}$ the FFT takes $\nu$ stages of $N/2$ butterflies with one twiddle multiplication each:

$$
\text{direct: } N^2 \qquad \text{FFT: } \frac{N}{2} \log_2 N \qquad N = 1024: \text{ about } 10^6 \text{ versus } 10^4
$$

**Decimation in time** [L17, L18]. Split $x[n]$ into $g[n] = x[2n]$ and $h[n] = x[2n+1]$, two N/2-point signals:

$$
X(e^{j\omega}) = G(e^{j2\omega}) + e^{-j\omega} H(e^{j2\omega})
$$

$$
X[k] = G[k] + W_N^k H[k] \qquad X[k + N/2] = G[k] - W_N^k H[k] \qquad k = 0, 1, \ldots, N/2 - 1
$$

Here $G[k]$ and $H[k]$ are N/2-point DFTs, and $W_N^k = e^{-j2\pi k/N}$ is the twiddle factor. One complex multiplication serves both outputs of a butterfly. The 2-point DFT is a butterfly with no twiddle: $X[0] = x[0] + x[1]$ and $X[1] = x[0] - x[1]$.

**Downsampling** [L17, MT2 sheet]. The sheet has the general M formula. The case $M = 2$, derived in Lecture 17 by multiplying by the impulse train $\tfrac{1}{2}(1 + (-1)^n)$, is:

$$
r[n] = x[2n] \longleftrightarrow R(e^{j\omega}) = \frac{1}{2} \left[ X(e^{j\omega/2}) + X(e^{j(\omega/2 - \pi)}) \right]
$$

$$
\frac{1}{N} \sum_{k=0}^{N-1} e^{-j2\pi kn/N} = \sum_{r=-\infty}^{\infty} \delta[n - rN]
$$

**Companions to the downsampling formula** [Text 4.6]

$$
x_e[n] = x[n/L] \text{ for } n = 0, \pm L, \pm 2L, \ldots \text{ and } 0 \text{ otherwise} \quad \longleftrightarrow \quad X_e(e^{j\omega}) = X(e^{j\omega L})
$$

- Downsampling by M causes no aliasing if $X(e^{j\omega}) = 0$ for $\pi/M \le \vert\omega\vert \le \pi$. The decimation filter is an ideal lowpass with gain 1 and cutoff $\pi/M$.
- After upsampling by L, the interpolation filter is an ideal lowpass with gain L and cutoff $\pi/L$.
- To change the rate by L/M: upsample by L, apply one lowpass with gain L and cutoff $\min(\pi/L, \pi/M)$, then downsample by M.

---

## 3. Problem 3: contextual topics (Lectures 19–25)

### 3.0 What to expect

Two 10-point parts drawn from the TDFT, the cepstrum, parametric signal modeling, the wavelet transform, compressed sampling and ML for DSP. Expect a definition, a short derivation, a small computation such as a P = 1 model or a cepstrum of a delay, or a "why" question. Lecture 25 opened its review with the TDFT and its resolution trade-off. In Lectures 20 and 21 the instructor crossed out several slides; those are marked as low priority below. Each topic ends with one-line answers to the "why" questions it invites.

### 3.1 Time-dependent Fourier transform (Ch. 10.2–10.3)

**Definition** [L19, L25, PS10]

$$
X_w[n, \omega) = \sum_{m=-\infty}^{\infty} w[m] x[n + m] e^{-j\omega m}
$$

The window $w[m]$ is nonzero only for $0 \le m \le N_w - 1$.

**Two views** [L19, L25, PS10 P1–P4]

$$
X_w[n_0, \omega) = \underset{m \to \omega}{\mathrm{DTFT}} \left\lbrace w[m] x[n_0 + m] \right\rbrace \qquad X_w[n, \omega_0) = x[n] \ast w[-n] e^{j\omega_0 n}
$$

- A column (fixed time) is the spectrum of one windowed segment.
- A row (fixed frequency) is $x[n]$ passed through a bandpass filter centered at $\omega_0$. Every row has the same bandwidth, set by the window:

$$
w[-n] e^{j\omega_0 n} \longleftrightarrow W(e^{j(\omega_0 - \omega)})
$$

**Lowpass (demodulation) form** [L19, PS10 P4]

$$
X_w[n, \omega_0) = e^{j\omega_0 n} \left[ \left( x[n] e^{-j\omega_0 n} \right) \ast w[-n] \right] \qquad w[-n] \longleftrightarrow W(e^{-j\omega})
$$

**Resolution** [L19, L25, PS10 P3]. Windowing convolves the spectrum with $W(e^{j\omega})$. For a rectangle of length $N_w$:

$$
W(e^{j\omega}) = e^{-j\omega (N_w - 1)/2} \frac{\sin(\omega N_w/2)}{\sin(\omega/2)} \qquad \text{peak } N_w \qquad \text{zeros at } \frac{2\pi k}{N_w} \qquad \text{main lobe about } \frac{4\pi}{N_w} \text{ wide}
$$

- Frequency resolution is about $4\pi/N_w$: two sinusoids must be farther apart than that to show up as two peaks. Lecture 19's example is $\cos(\pi n/4) + \cos(3\pi n/8)$, spaced $\pi/8$ apart. With $N_w = 8$ the main lobe is $\pi/2$ wide and you see one blob; with $N_w = 64$ it is $\pi/16$ wide and you see two peaks.
- Bin resolution $2\pi/N$ of an N-point DFT, with $N \ge N_w$: a larger N only samples the same DTFT more densely. It never separates components that the window has merged.
- A longer window gives better frequency resolution and worse time resolution; a shorter window does the reverse [L19, L25].

**Properties** [L19]

$$
X_w[n, \omega) = X_w[n, \omega + 2\pi k) \qquad x[n] \text{ real} \Longrightarrow X_w[n, \omega) = X_w^{\ast}[n, -\omega) \qquad x[n - n_0] \longrightarrow X_w[n - n_0, \omega)
$$

**Inverse relations** [L19, PS10 P5, Text 10.3.1]

$$
x[n] = \frac{1}{2\pi w[0]} \int_{-\pi}^{\pi} X_w[n, \omega) d\omega \qquad x[n + m] = \frac{1}{2\pi w[m]} \int_{-\pi}^{\pi} X_w[n, \omega) e^{j\omega m} d\omega
$$

$$
x[n] = \frac{1}{2\pi W(e^{j0})} \sum_{m=-\infty}^{\infty} \int_{-\pi}^{\pi} X_w[m, \omega) e^{j\omega(n - m)} d\omega
$$

Relation I inverts each column at time zero and needs $w[0] \ne 0$. Relation II sums the shifted inverse transforms of all the columns and needs $W(e^{j0}) \ne 0$.

**Discrete TDFT** [L19, L23]

$$
X_w[n, k] = X_w[nL, 2\pi k/M) \qquad L = \text{temporal sampling factor} \qquad M = \text{frequency sampling factor}
$$

If $M \ge N_w$, each column is an M-point DFT, computed with the FFT:

$$
X_w[n_0, k] = \sum_{m=0}^{M-1} w[m] x[n_0 L + m] e^{-j2\pi km/M} \qquad \text{an M-point DFT in m}
$$

Each row k is $x[n]$ through a bandpass filter centered at $2\pi k/M$, the same bandwidth for every k, then downsampled by L [L23].

**Filter-bank summation (FBS)** [L19]

$$
x[n] = \frac{1}{M w[0]} \sum_{k=0}^{M-1} X_w[n, k] \qquad \text{needs } L = 1 \text{ and } w[kM] = 0 \text{ for } k \ne 0
$$

Sum all M rows at each time. Any window no longer than M meets the second condition.

**Generalized FBS (GFBS)**, for $L \gt 1$ [L19]. Upsample each channel by L, filter it with a synthesis window $f[n]$ modulated to that channel, and sum:

$$
y[n] = \frac{1}{M} \sum_{k=0}^{M-1} \sum_{i=-\infty}^{\infty} f[n - iL] e^{j2\pi k(n - iL)/M} X_w[i, k]
$$

$$
\text{GFBS condition:} \quad \sum_{i=-\infty}^{\infty} f[n - iL] w[n - iL - pM] = \delta[p] \quad \text{for all } n
$$

- Critical sampling is $L = M$: the whole bank sends as many samples per unit time as the input has. Transmit with $w[-n] e^{j2\pi kn/M}$ then downsample by L; receive by upsampling by L then $f[n] e^{j2\pi kn/M}$; the aliasing cancels.
- Example: $L = M = 2$ with $w = f = [1, 1]$ on $n = 0, 1$ satisfies the condition.

**Overlap-add** [Text 10.3.4, Text 10.3.5]

$$
X_r[k] = X_w[rR, 2\pi k/N) \qquad \text{recoverable if } N \ge N_w \text{ and } R \le N_w
$$

$$
\sum_{r} w[n - rR] = C \text{ for all } n \quad \Longrightarrow \quad x[n] = \frac{1}{C} \sum_{r} x_r[n - rR] \qquad x_r[m] = x[rR + m] w[m]
$$

**In one line**

- Why does a longer window resolve closer frequencies? Its main lobe, about $4\pi/N_w$, is narrower.
- Why can't zero-padding fix poor resolution? It only samples the same smeared DTFT more densely.
- What is a row? A bandpass-filtered version of $x[n]$; all rows have the same bandwidth and different center frequencies.

### 3.2 Cepstrum and homomorphic deconvolution (Ch. 13)

**Central idea** [L20]. Turn a convolution into a sum, then separate the parts:

$$
y = x \ast h \quad \Longrightarrow \quad \log Y(e^{j\omega}) = \log X(e^{j\omega}) + \log H(e^{j\omega}) \quad \Longrightarrow \quad \hat{y}[n] = \hat{x}[n] + \hat{h}[n]
$$

**Definitions** [L20, PS11 P1, PS11 P3, Text 13.1, Text 13.2]

$$
\hat{x}[n] = \frac{1}{2\pi} \int_{-\pi}^{\pi} \log X(e^{j\omega}) e^{j\omega n} d\omega \qquad \log X(e^{j\omega}) = \log \left\vert X(e^{j\omega}) \right\vert + j \arg X(e^{j\omega})
$$

$$
\hat{y}[n] = \mathcal{Z}^{-1} \left\lbrace \log Y(z) \right\rbrace \qquad x[n] = \mathcal{Z}^{-1} \left\lbrace \exp\left(\hat{X}(z)\right) \right\rbrace
$$

- The framework is cepstrum, then a window called a lifter, then the inverse cepstrum. Liftering multiplies in quefrency, which is convolution in frequency [L20].
- The complex log is $\log(\vert r \vert e^{j\angle r}) = \log\vert r \vert + j\angle r$.

**Properties** [L20 slide 5]. The complex cepstrum is real-valued, infinitely long, and decays at least as fast as $1/\vert n \vert$. It is causal for a minimum-phase signal (all poles and zeros inside the unit circle) and anticausal for a maximum-phase signal (all outside).

**First-order example** [L20]

$$
X(z) = 1 - \tfrac{1}{2} z^{-1} \quad \Longrightarrow \quad \hat{X}(z) = \log\left(1 - \tfrac{1}{2} z^{-1}\right) = -\sum_{n=1}^{\infty} \frac{(1/2)^n}{n} z^{-n} \quad \Longrightarrow \quad \hat{x}[n] = -\frac{(1/2)^n}{n} u[n-1]
$$

The key series is $\log(1 - v) = -\sum_{n=1}^{\infty} v^n / n$ for $\vert v \vert \lt 1$. The result is real, infinitely long, decays like $1/n$, and is zero for $n \lt 0$ because $x[n]$ is minimum phase.

**Cepstrum of a delay** [L20 slide 6, PS11 P2]

$$
x[n] = \delta[n - n_0] \quad \Longrightarrow \quad \hat{x}[n] = -n_0 \frac{\cos(\pi n)}{n} = -n_0 \frac{(-1)^n}{n} \text{ for } n \ne 0 \qquad \hat{x}[0] = 0
$$

The integral behind it, done by parts, is $\int_{-\pi}^{\pi} \omega e^{j\omega n} d\omega = \frac{2\pi\cos(\pi n)}{jn}$ for $n \ne 0$.

**Blind deconvolution of minimum- and maximum-phase signals** [L20 slide 7, PS11 P3]. Let $y = x \ast h$ with $x$ maximum phase and $h$ minimum phase. Multiply the cepstrum by a lifter and invert:

$$
\text{lifter } u[-n] \Longrightarrow e^{\hat{h}[0]} x[n] \qquad \text{lifter } u[n] \Longrightarrow e^{\hat{x}[0]} h[n]
$$

**Ambiguities** [L20 slide 9]

- Amplitude: $x \ast h = (\tfrac{1}{2} x) \ast (2h)$, so the split of the gain is unknowable, and a negative overall gain cannot go through the log.
- Shift: $x[n-1] \ast h[n+1] = x \ast h$, so a delay cannot be assigned to either signal; remove any linear-phase factor $y[n - n_0]$ before taking the cepstrum.

**Crossed out in Lecture 20 (low priority).** The cepstrum formula for a rational $X(z)$ and all the computation methods: the DFT method with phase unwrapping and its time aliasing, the derivative method, polynomial rooting and the recursive method. The formula is still why minimum phase gives a causal cepstrum. Take $A \gt 0$ and every $\vert a_k \vert, \vert b_k \vert, \vert c_k \vert, \vert d_k \vert$ less than 1 in

$$
X(z) = A \frac{\prod_{k} \left(1 - a_k z^{-1}\right) \prod_{k} \left(1 - b_k z\right)}{\prod_{k} \left(1 - c_k z^{-1}\right) \prod_{k} \left(1 - d_k z\right)}
$$

$$
\hat{x}[0] = \log A \qquad \hat{x}[n] = \sum_{k} \frac{c_k^n}{n} - \sum_{k} \frac{a_k^n}{n} \text{ for } n \gt 0 \qquad \hat{x}[n] = \sum_{k} \frac{b_k^{-n}}{n} - \sum_{k} \frac{d_k^{-n}}{n} \text{ for } n \lt 0
$$

**Textbook only (lowest priority)** [Text 13.1, Text 13.5.3, Text 13.9]. The real cepstrum, minimum phase from the real cepstrum, and the echo model:

$$
c_x[n] = \frac{1}{2\pi} \int_{-\pi}^{\pi} \log \left\vert X(e^{j\omega}) \right\vert e^{j\omega n} d\omega = \frac{\hat{x}[n] + \hat{x}^{\ast}[-n]}{2} \qquad \hat{x}[n] = c_x[n] \left(2u[n] - \delta[n]\right) \text{ for real minimum-phase } x[n]
$$

$$
p[n] = \delta[n] + \alpha \delta[n - N_0] \quad \vert\alpha\vert \lt 1 \quad \Longrightarrow \quad \hat{p}[n] = \sum_{k=1}^{\infty} (-1)^{k+1} \frac{\alpha^k}{k} \delta[n - kN_0]
$$

**In one line**

- What is the point? Convolution becomes addition, so a lifter can separate the two signals.
- Why is the cepstrum of a real signal real? $\log\vert X \vert$ is even and the unwrapped phase is odd.
- Why does minimum phase give a causal cepstrum? Each factor $\log(1 - a z^{-1})$ with $\vert a \vert \lt 1$ expands in negative powers of z only.

### 3.3 Parametric signal modeling (Ch. 11.1–11.3)

**Why** [L21]. High-resolution spectral analysis, since a DFT of an N-point record is limited by its window. And bandwidth reduction: an N = 256 record needs 256 DFT values, but a model with P = 10 needs only $P + 1 = 11$ numbers.

**The all-pole model** [L21]

$$
H(z) = \frac{G}{1 + \sum_{k=1}^{P} a_k z^{-k}} = \frac{G z^P}{z^P + \sum_{k=1}^{P} a_k z^{P-k}} \qquad y[n] = G x[n] - \sum_{k=1}^{P} a_k y[n-k]
$$

- It has P poles and P zeros at the origin. The parameters are $G$ and $a_1, \ldots, a_P$, so $Q = P + 1$ numbers.
- Its frequency response is $G / (1 + \sum_k a_k e^{-j\omega k})$, provided all the poles are inside the unit circle.
- Note the plus sign in the denominator, opposite to the sheet's difference equation.

**The problem** [L21]. Given an N-point $g[n]$, find a causal $h[n]$ with $P \lt N$ poles and all zeros at the origin, such that $\vert H(e^{j\omega}) \vert$ is a good approximation of $\vert G(e^{j\omega}) \vert$, the DTFT magnitude of $g[n]$.

**Indirect least squares, or inverse modeling** [L21]

$$
e[n] = g[n] + \sum_{k=1}^{P} a_k g[n-k] = g[n] \ast f[n] \qquad F(z) = 1 + \sum_{k=1}^{P} a_k z^{-k} = \frac{G}{H(z)}
$$

$$
E_I = \sum_{n=0}^{\infty} e^2[n] \qquad \frac{\partial E_I}{\partial a_m} = 0 \quad m = 1, \ldots, P
$$

- $f[n]$, the impulse response $1, a_1, \ldots, a_P$ of length $P + 1$, is the inverse filter of $h[n]$: $h \ast f = G\delta$.
- If $g[n]$ were exactly all-pole, $e[n]$ would equal $G\delta[n]$. It can't be, since $g[n]$ is finite, so choose the $a_k$ to make $e[n]$ look like an impulse.
- $e[0] = g[0]$ whatever the $a_k$ are, because $g[n] = 0$ for $n \lt 0$. So minimizing $E_I$ pushes $e[n]$ toward 0 for $n \gt 0$.
- The indirect error is used because it gives equations that are linear in the parameters.

**Normal equations** [L21, circled on the slide]

$$
r[m] + \sum_{k=1}^{P} a_k r[m - k] = 0 \quad m = 1, \ldots, P \qquad r[0] + \sum_{k=1}^{P} a_k r[k] = G^2
$$

$$
r[m] = \sum_{n} g[n] g[n - m] = g[m] \ast g[-m] \qquad r[-m] = r[m]
$$

In matrix form, the $(P+1) \times (P+1)$ symmetric Toeplitz matrix with entries $r[\vert i - j \vert]$ times the vector $1, a_1, \ldots, a_P$ equals the vector $G^2, 0, \ldots, 0$.

- $P = 1$: $a_1 = -r[1]/r[0]$ and $G^2 = r[0] - r[1]^2/r[0]$.
- $P = 2$: solve $r[1] + a_1 r[0] + a_2 r[1] = 0$ and $r[2] + a_1 r[1] + a_2 r[0] = 0$, then $G^2 = r[0] + a_1 r[1] + a_2 r[2]$.

The derivation slides and the "value of G" slide were crossed out, so know the result rather than the derivation. Choosing $G^2 = E_I$ makes the autocorrelations of the data and the model agree for lags 0 to P.

**In one line**

- Why the indirect error? It makes the equations linear in $a_k$; matching $\vert H \vert$ to $\vert G \vert$ directly is nonlinear.
- Why all-pole? $P + 1$ numbers can describe sharp spectral peaks, without the window's resolution limit.

### 3.4 Generalized TDFT, constant-Q filter banks and the wavelet transform

**Uniform versus non-uniform** [L23]. Each row of the discrete TDFT is a bandpass filter $H_k(e^{j\omega}) = W(e^{-j(\omega - 2\pi k/M)})$ followed by downsampling by L. All rows have the same bandwidth and different centers. The generalized TDFT lets the window depend on frequency:

$$
X_w^G[n, \omega) = \sum_{m=-\infty}^{\infty} w_{\omega}[m] x[n + m] e^{-j\omega m} \qquad X_w^G[n, \omega_0) = x[n] \ast w_{\omega_0}[-n] e^{j\omega_0 n}
$$

The result is a non-uniform filter bank: rows can have different bandwidths.

**Constant-Q** [L23]. Center frequency over bandwidth is the same for every filter:

$$
\frac{\omega_k}{BW_k} = Q
$$

Lecture 23's bank: $H_0$ covers $[\pi/2, \pi]$ with center $3\pi/4$ and bandwidth $\pi/2$; $H_1$ covers $[\pi/4, \pi/2]$ with center $3\pi/8$ and bandwidth $\pi/4$; $H_2$ covers $[\pi/8, \pi/4]$; and so on, so $Q = 1.5$. The last, lowest filter has the same bandwidth as the one just above it.

**Wavelet transform** [L23]. A particular constant-Q bank, built as a binary tree:

- Row 1: $x[n]$ through a highpass filter, then downsample by 2. Center $3\pi/4$, bandwidth $\pi/2$.
- Row 2: $x[n]$ through the lowpass filter, downsample by 2, then highpass and downsample by 2 again. Center $3\pi/8$, bandwidth $\pi/4$.
- Repeat on the lowpass branch. The second row covers $[\pi/4, \pi/2]$ because the lowpass and downsampling stretch $[0, \pi/2]$ onto $[0, \pi]$, and the highpass then keeps the top half.

$$
H_{LPF}(e^{j\omega}) + H_{HPF}(e^{j\omega}) = 1
$$

- The slide calls this condition the key to the wavelet transform, and calls $h_{LPF}[n]$ the mother wavelet. Use that wording on the exam; in the wider literature the lowpass filter defines the scaling function and the highpass defines the wavelet.
- The higher a row's center frequency, the larger its bandwidth and so the greater its data rate. Row k keeps $2^{-k}$ of the input rate, and the rows plus the last lowpass branch add up to the input rate.
- Compared with the TDFT, which tiles time and frequency uniformly, wavelets use long effective windows at low frequencies (fine frequency resolution) and short ones at high frequencies (fine time resolution).

**In one line**

- What is constant-Q? Bandwidth grows in proportion to center frequency.
- What is the wavelet transform? A binary tree of lowpass and highpass filters, each followed by downsampling by 2.

### 3.5 Compressed sampling

**Uniform sampling review** [L24, L15]

$$
g(t) = x(t) \sum_{k=-\infty}^{\infty} \delta(t - kT) = \sum_{k=-\infty}^{\infty} x(kT) \delta(t - kT) \qquad \text{no aliasing if } \frac{2\pi}{T} \gt 2\omega_h
$$

Sampling every T repeats the spectrum every $2\pi/T$. Only the values $x(kT)$ survive in $g(t)$.

**The problem and the answer** [L24]. How can we reduce the number of samples the hardware produces before any processing? For sparse signals, which have only a few nonzero components in some transform domain (DFT, DCT, wavelet), sample at a low average rate with randomly varying intervals. The average rate can be far below the Nyquist rate. The hardware samples; software does the DFT-based reconstruction.

**The linear-algebra model** [L24]

$$
y = \Phi x = \Phi \Psi s = A s \qquad \Phi \in \mathbb{R}^{m \times N} \qquad \Psi \in \mathbb{C}^{N \times N} \qquad A = \Phi\Psi \in \mathbb{C}^{m \times N} \qquad \Vert s \Vert_0 = k
$$

- $\Phi$, the sensing matrix, lives in hardware: m random rows of the identity (random sampling times) or random $\pm 1$ entries. Its design goal is incoherence with every basis.
- $\Psi$, the sparsity basis, lives in software: the inverse DFT for tones, the DCT or wavelets for images. Its design goal is to make $s$ as sparse as possible.
- With random rows of the identity and the inverse DFT, $A$ is m random rows of the inverse-DFT matrix: a short, fat system with m equations and N unknowns. Because $\Phi$ knows nothing about $\Psi$, one random sensor works for any sparse basis.

**Why random beats uniform** [L24]. Sampling multiplies by a mask $p[n]$, which convolves the spectrum:

$$
y_{zf}[n] = x[n] p[n] \longleftrightarrow Y_{zf}[k] = \frac{1}{N} \left( X \circledast_N P \right)[k]
$$

- Uniform mask, every L-th sample with $L = N/m$: $P[k]$ is a comb of L spikes of height m. Every true peak is copied $L - 1$ more times at full height: coherent aliasing, which no algorithm can undo.
- Random mask with m ones: $P[0] = m$, while the other $P[k]$ are random walks of size about $\sqrt{m}$. True peaks stand about $\sqrt{m}$ times above a flat floor of "grass": incoherent leakage that can be peeled away.
- Toy example with $N = 8$ and $m = 4$: samples at $n = 0, 2, 4, 6$ make $\cos(2\pi n/8)$ and $\cos(6\pi n/8)$ identical, while samples at $n = 0, 1, 3, 6$ make them orthogonal: the inner product is $1 - 0.5 - 0.5 + 0 = 0$.

**Incoherence and the sample count** [L24]

$$
\mu(A) = \max_{i \ne j} \left\vert \langle a_i, a_j \rangle \right\vert \approx \mathcal{O}\left(\sqrt{\log N / N}\right)
$$

$$
m \ge C k \log N \quad \Longrightarrow \quad \text{every k-sparse s is recovered exactly from } y = \Phi\Psi s \text{ with overwhelming probability}
$$

The second line is the Candès–Romberg–Tao theorem. Random unit-length rows have typical inner products near $1/\sqrt{N}$, because the variance of the sum is $1/N$; a Hoeffding bound and a union bound give the worst case.

**Recovery** [L24]

$$
\hat{s} = \arg\min_{s} \Vert s \Vert_1 \quad \text{subject to} \quad A s = y \qquad \hat{x} = \Psi \hat{s}
$$

- Basis pursuit is the convex problem above; with noise, use $\Vert A s - y \Vert_2 \le \epsilon$ as the constraint (LASSO). The $\ell_1$ norm favors sparse corner solutions.
- Orthogonal matching pursuit (OMP) is greedy: correlate the residual with the columns, $A^H r$, and pick the tallest peak; add that index to the support; solve a small least-squares fit on the chosen columns and subtract; repeat. It costs about $\mathcal{O}(kmN)$.
- Thresholding alone fails, because a weak tone can sit below a strong tone's sidelobe grass. Subtracting the strong tone's exact waveform removes its grass everywhere.

**Hardware and uses** [L24]. A random-clock ADC samples at pseudo-random instants, at an average rate far below $2B$. A random demodulator mixes with a $\pm 1$ chip sequence at the Nyquist rate, integrates and dumps, then uses a slow ADC. Applications: faster MRI, wideband cognitive radio, single-pixel cameras.

**In one line**

- What is needed? Sparsity in some basis, incoherent (random) sampling, and nonlinear recovery: $\ell_1$ minimization or a greedy method.
- Why not uniform subsampling? It makes identical alias copies (coherent ghosts) that cannot be untangled.
- How many samples? About $C k \log N$: you pay for information, not bandwidth.

### 3.6 ML for DSP: adaptive STFT for keyboard-click removal

From Lecture 25. STFT is another name for the TDFT.

**The problem**

- Speech is quasi-stationary over 20–40 ms with energy in narrow pitch harmonics, so it wants long windows for sharp frequency resolution.
- Keyboard clicks are 1–3 ms bursts with broadband energy from 0 to 8+ kHz, so they want short windows to isolate them in time.

**Why classical tools fail**

- LTI filters: clicks are broadband, so removing their frequencies also removes speech formants and consonants, and a time-invariant filter treats quiet vowels and loud clicks the same way.
- Stationary spectral subtraction or Wiener filtering: they assume steady noise, but clicks appear and vanish in about 2 ms, leaving "musical noise".
- Amplitude clipping: soft clicks get through, loud speech gets distorted, and it cannot tell a click from a /p/ or /t/.

**The fixed-window trade-off.** A 64 ms window gives crisp harmonics but smears each click across 64 ms. A 4 ms window gives sharp clicks but blurs the harmonics. In TDFT terms, the window length $N_w$ sets both the main-lobe width, about $4\pi/N_w$, and the time span.

**The adaptive fix.** Use about 32 ms during steady speech and about 6 ms around a keystroke. Hand-made rules fail: "shrink on energy jumps" misses soft clicks inside vowels and fires at every syllable; "shrink on spectral flatness" erases consonants such as /s/, /f/, /t/ and /k/; abrupt switching causes glitches.

**Why ML helps**

- It learns multi-scale context from waveform shape, spectral tilt and neighboring frames.
- It learns to separate a click (1–3 ms, flat spectrum to 8+ kHz, random timing) from a /t/ (15–30 ms burst, energy at 2–5 kHz, followed by a vowel).
- It predicts smooth window-length trajectories, which avoids overlap-add boundary artifacts.
- It is trained directly for clean, intelligible speech.

**Takeaways.** The uncertainty trade-off is real; adaptivity solves the physics; rules are brittle but patterns are learnable; DSP and ML work best together. ML acts as the controller, and DSP keeps the exact transforms, perfect reconstruction and a clear meaning for window width as time versus frequency resolution.

### 3.7 Also lectured, but not on the Problem 3 list (Lecture 22)

**DCT** [L22, Text 8.8]. The DCT represents a real N-point signal with a real N-point transform, and its energy compaction suits compression: the fraction of energy in the first K coefficients is highest for the KLT, then the DCT, then the DFT. The KLT's basis must be computed for each image. The DCT is also a common sparsity basis in compressed sampling.

DCT-1, with $\alpha[n] = 1/2$ at $n = 0$ and $n = M - 1$ and 1 otherwise:

$$
C^{1}[k] = 2\sum_{n=0}^{M-1} \alpha[n] x[n] \cos\left(\frac{\pi k n}{M - 1}\right) \qquad x[n] = \frac{1}{M - 1} \sum_{k=0}^{M-1} \alpha[k] C^{1}[k] \cos\left(\frac{\pi k n}{M - 1}\right)
$$

DCT-2, with $\beta[0] = 1/2$ and $\beta[k] = 1$ otherwise:

$$
C^{2}[k] = 2\sum_{n=0}^{M-1} x[n] \cos\left(\frac{\pi k (2n + 1)}{2M}\right) \qquad x[n] = \frac{1}{M} \sum_{k=0}^{M-1} \beta[k] C^{2}[k] \cos\left(\frac{\pi k (2n + 1)}{2M}\right)
$$

- Fast DCT-1: take the DFT of length $2M - 2$, call it $X_{\alpha}[k]$, of $\alpha[n] x[n]$; then $C^{1}[k] = 2\mathrm{Re} \lbrace X_{\alpha}[k] \rbrace$.
- Fast DCT-2: take the 2M-point DFT $X[k]$ of $x[n]$; then $C^{2}[k] = 2\mathrm{Re} \lbrace X[k] e^{-j\pi k/(2M)} \rbrace$.
- Where they come from: DCT-1 samples the DTFT of $x_{\alpha}[n] + x_{\alpha}[-n]$ at $2\pi k/(2M - 2)$, and DCT-2 samples $e^{-j\omega/2}$ times the DTFT of $x[n] + x[-n-1]$ at $2\pi k/(2M)$.

**Multidimensional DSP** [L22]. The 2D DTFT and 2D DFT are 1D transforms along rows, then along columns. A separable signal $x_1[n_1] x_2[n_2]$ has transform $X_1(e^{j\omega_1}) X_2(e^{j\omega_2})$. LSI systems perform 2D convolution. The ideal 2D lowpass is $\frac{\sin(\Omega_1 n_1)}{\pi n_1} \frac{\sin(\Omega_2 n_2)}{\pi n_2}$. The exponential $e^{j(\omega_1 n_1 + \omega_2 n_2)}$ has wavefronts oriented at $\theta = \arctan(\omega_2/\omega_1)$ with wavelength $\lambda = 2\pi / \sqrt{\omega_1^2 + \omega_2^2}$.

---

## 4. Math properties to know

### 4.1 Pure math identities and tricks (all problems)

- For integer n: $e^{j2\pi n} = 1$, $e^{j\pi n} = (-1)^n = \cos(\pi n)$, and $\sin(\pi n) = 0$. [MT1 2A, PS11 P2]
- Discrete-time frequency only matters mod $2\pi$. Reduce to $-\pi \lt \omega \le \pi$ before evaluating $H$, for example $\cos\left((2\pi - \omega_0)n + \phi\right) = \cos(\omega_0 n - \phi)$. [PS01 2.62, PS02 2.41]
- Shifted geometric sum: $\sum_{n=n_1}^{n_2} \alpha^n = \frac{\alpha^{n_1} - \alpha^{n_2 + 1}}{1 - \alpha}$ for $\alpha \ne 1$. [PS03 3.40, PS08 8.8]
- Complex algebra: $\vert X \vert^2 = X X^{\ast}$; clear a denominator with its conjugate, $\frac{1}{a + jb} = \frac{a - jb}{a^2 + b^2}$; take the angle in the correct quadrant; $\vert r / r^{\ast} \vert = 1$. [PS02 2.32, L10]
- Removable singularities: $\frac{\sin(\omega_c n)}{\pi n}$ equals $\frac{\omega_c}{\pi}$ at $n = 0$, and $\frac{\sin(N\omega/2)}{\sin(\omega/2)}$ equals N at $\omega = 0$. [PS02 2.45, PS10 P3]
- Odd times even is odd, and an odd function integrates to 0 over $[-\pi, \pi]$. [PS11 P1, PS02 2.37c]
- Orthogonality: $\int_{-\pi}^{\pi} e^{j\omega m} d\omega = 2\pi\delta[m]$ for integer m. [PS10 P5]
- Re-indexing sums with $k = n + m$, $m = -n$ or $m = N - n$, and splitting a symmetric sum around its center. [PS06 5.57, PS09 8.34, PS10 P2]
- Swapping a finite sum with an integral. [PS10 P5]
- Integration by parts, $\int u dv = uv - \int v du$. [PS11 P2]
- Complex log: $\log(ab) = \log a + \log b$ and $\log(re^{j\theta}) = \log r + j\theta$, with $\theta$ unwrapped; $\log(1 - v) = -\sum_{n=1}^{\infty} v^n/n$ for $\vert v \vert \lt 1$. [L20, PS11 P1, PS11 P3]
- Uniqueness: if two DFT or z-transform expansions agree for every k or z, the sequences are equal, so you can match coefficients. [PS09 8.34]
- Real-coefficient polynomials have conjugate roots. For $z^2 + bz + c$ with complex roots, $\vert z \vert = \sqrt{c}$. [PS05 5.28, MT2 1C]
- Roots of a power: $z^2 = -1/4$ gives $z = \tfrac{1}{2} e^{j(\pi/2 + \pi k)}$ for $k = 0, 1$. [L3, L4]

**Sum-to-product with exponentials.** Behind every Dirichlet and sinc simplification. [MT1 Problem 2, PS01 2.62, PS05 5.37, PS09 8.27]

$$
e^{ja} + e^{jb} = 2\cos\left(\frac{a - b}{2}\right) e^{j(a + b)/2} \qquad e^{ja} - e^{jb} = 2j \sin\left(\frac{a - b}{2}\right) e^{j(a + b)/2}
$$

**Roots of unity** [L17, MT2 2C, MT2 3A, MT1 1D, PS08 8.6c]

$$
\sum_{k=0}^{N-1} e^{j2\pi kn/N} = N \text{ if } n \text{ is a multiple of } N \text{ and } 0 \text{ otherwise}
$$

$$
z^N = 1 \iff z = e^{j2\pi k/N} \qquad z^N = -1 \iff z = e^{j(2k+1)\pi/N} \qquad k = 0, 1, \ldots, N-1
$$

### 4.2 System properties (Problem 1)

- Linear, time-invariant, memoryless. Causal: $h[n] = 0$ for $n \lt 0$. BIBO stable: $\sum_n \vert h[n] \vert \lt \infty$, which is the same as the ROC containing $\vert z \vert = 1$. [L3]
- An absolutely summable signal has a convergent DTFT, and $X(e^{j\omega}) = X(z)$ at $z = e^{j\omega}$ only when the unit circle is in the ROC. [L2, L3]
- Convolution is commutative, associative and distributive, so cascaded LTI systems can be reordered. [L1, PS01 2.30]
- Every FIR filter has all its poles at the origin, so its ROC is $\vert z \vert \gt 0$, it is stable, and its frequency response always exists. A causal IIR filter is stable exactly when all its poles are inside the unit circle. [L4]
- A filter is practical when each output needs a finite number of multiplications and additions. [L4]
- The shortcut $y[n] = H(z_0) z_0^n$ needs $z_0$ inside the ROC. [MT2 1C]
- Linearity lets you treat each input component on its own: sinusoids through the frequency response, impulses and steps through time-domain convolution. [PS02 2.45]

### 4.3 DTFT properties beyond the sheet (Problem 1)

- The DTFT is periodic in ω with period $2\pi$. [L2]
- For real $x[n]$, $X(e^{-j\omega}) = X^{\ast}(e^{j\omega})$, so $\vert X \vert$ is even and $\arg X$ is odd. [L5, PS11 P1]
- $\mathrm{Re} \lbrace X(e^{j\omega}) \rbrace \longleftrightarrow \frac{x[n] + x^{\ast}[-n]}{2}$ and $j \mathrm{Im} \lbrace X(e^{j\omega}) \rbrace \longleftrightarrow \frac{x[n] - x^{\ast}[-n]}{2}$. For real x these are the even part and the odd part. [PS04 2.55f]
- Real and even in time gives real and even in frequency. Real and odd gives imaginary and odd.
- A real signal symmetric about $n_0$ has $X(e^{j\omega}) = G(e^{j\omega}) e^{-j\omega n_0}$ with $G$ real, which is linear phase. [PS04 2.55c]
- Multiplying by $(-1)^n$ shifts the spectrum by $\pi$, which turns a lowpass filter into a highpass filter. [PS05 5.25a, MT2 3B]
- The ideal lowpass impulse response is not absolutely summable, so its DTFT converges only in the mean-square sense. [Text 2.7]

### 4.4 z-transform and ROC properties (Problem 1)

- The ROC is a ring centered at the origin. It contains no poles and is bounded by poles, or by 0 and ∞.
- Right-sided: outside the outermost pole. Left-sided: inside the innermost pole. Two-sided: a ring. Finite length: the whole plane except possibly $z = 0$ or $z = \infty$. [L3]
- Causal: the ROC includes $z = \infty$. A causal FIR filter has ROC $\vert z \vert \gt 0$. [L4, MT1 1D]
- Stable: the ROC contains the unit circle. Causal and stable: all poles strictly inside the unit circle. [PS03 3.21, PS03 3.40, MT2 1A]
- The ROC of $Y = XH$ contains the intersection of the two ROCs and can be larger if a pole is cancelled. [MT1 2C, PS03 3.30a, PS03 3.21e]
- Time reversal maps each pole or zero $p$ to $1/p$ and the ROC $R$ to $1/R$. A shift by $n_0$ adds poles or zeros at $z = 0$ or $z = \infty$. [PS03 3.37]
- To count poles at the origin, rewrite $H(z)$ in positive powers of z. For example, $1 + z^{-1} + z^{-2} + z^{-3} + z^{-4} = \frac{z^4 + z^3 + z^2 + z + 1}{z^4}$ has 4 poles at $z = 0$. [L3, MT1 1D]
- A pole and a zero at the same place cancel. That is how an FIR filter gets a recursive realization. [L4, MT1 1B, MT2 1B]

### 4.5 Pole-zero geometry and system classes (Problems 1 and 2)

- A zero on the unit circle at $e^{j\theta}$ makes $H(e^{j\theta}) = 0$, so a sinusoid at $\theta$ is removed completely. If h is real, its mirror at $-\theta$ is removed too. [MT1 3b]
- A pole near the unit circle makes a peak. A pole right next to a zero on the circle makes a sharp notch. [L9, PS05 5.28c]
- A pole at $a$ together with a zero at $1/a^{\ast}$ gives a flat magnitude: an all-pass factor. [L10, PS05 5.28c]
- Among systems with the same magnitude response, the minimum-phase one has the least group delay and builds up energy fastest. It is the only one with a causal, stable inverse. [Text 5.2.2, Text 5.6.3]

### 4.6 Generalized linear phase (Problems 1 and 2)

| Type | Symmetry | Length | Order M | β | Forced zeros | Cannot be |
|---|---|---|---|---|---|---|
| I | symmetric | odd | even | 0 | none | no restriction |
| II | symmetric | even | odd | 0 | $z = -1$ | highpass, bandstop |
| III | antisymmetric | odd | even | $\pi/2$ | $z = 1$ and $z = -1$ | lowpass, highpass, bandstop |
| IV | antisymmetric | even | odd | $\pi/2$ | $z = 1$ | lowpass, bandstop |

- Multiplying by $(-1)^n$: with M even, Type I stays Type I and Type III stays Type III. With M odd, Types II and IV swap. Lowpass and highpass swap. [MT2 3B, PS05 5.58]
- Cascades: symmetric with symmetric is symmetric, symmetric with antisymmetric is antisymmetric, antisymmetric with antisymmetric is symmetric. Orders and delays add. [PS06 5.46]
- Constant group delay comes from linear phase. The phase delay equals the group delay only when $\beta = 0$, that is, when the phase line passes through the origin. [L7, MT2 1D]
- You can read the group delay straight off the impulse response: it is the center of symmetry. [L8, MT1 1C, PS06 5.19]
- Causal IIR filters cannot have generalized linear phase. [L10, L11]

### 4.7 Minimax (Parks–McClellan) properties (Problem 2)

- For Type I, $A(e^{j\omega})$ is a degree-L polynomial in $\cos\omega$, so the alternation theorem applies with $L + 2$ alternations. [L13, PS07, MT2 2B]
- The optimum is unique and equiripple: the weighted error has the same peak size $\delta$ in every band. [L13, L14, PS07]
- $\omega = 0$ and $\omega = \pi$ are always local extrema of A, and the band edges $\omega_p$ and $\omega_s$ are always alternation points. [MT2 2B]
- A degree-L polynomial has at most $L - 1$ interior extrema (points of zero slope). [L13]
- Raising the order or widening the transition band lowers $\delta$. [L14, Text 7.7.4]

### 4.8 DFT and FFT properties (Problem 2)

- The DFT treats $x[n]$ and $X[k]$ as one period of N-periodic sequences, so shifts and flips are circular. [L15, MT2 2D, PS08 8.10]
- $x[-n]$ is not an N-point signal, so there is no ordinary flip property; the DFT flip is circular. [L15]
- By the sheet's definition, an N-point signal is also an (N+1)-point signal. A signal is N-point but not (N−1)-point exactly when it is zero outside $0 \le n \le N-1$ and $x[N-1] \ne 0$. [MT2 2A]
- Sampling in frequency means aliasing in time, and sampling in time means aliasing in frequency. [L15, PS08 8.7]
- Zero-padding adds no information. It only samples the same DTFT more densely. [L16, PS08 8.32a]
- For real $x[n]$: $X[0]$ is real, $X[N/2]$ is real when N is even, and $\vert X[k] \vert = \vert X[N - k] \vert$. [Text 8.6.4]
- Circular convolution equals linear convolution once N is at least the length of the linear convolution. [L16, PS09 8.30]
- The FFT works because $W_N$ has only N distinct values; decimation in time splits even and odd samples, and the 2-point DFT needs no multiplication. [L17, L18]

### 4.9 TDFT properties (Problem 3)

- For fixed n it is an ordinary DTFT, so it is periodic in ω with period $2\pi$. [L19, PS10 P1]
- For fixed ω it is the output of an LTI filter. The whole transform is a bank of bandpass filters built from the mirrored, modulated window, which is equivalent to demodulating, lowpass filtering with $W(e^{-j\omega})$, and remodulating. [L19, PS10 P3, PS10 P4]
- Inverse relation I needs $w[0] \ne 0$; relation II needs $W(e^{j0}) \ne 0$. [L19, PS10 P5]
- Window length is a trade-off: a longer window gives finer frequency resolution and coarser time resolution. [L19, L25]

### 4.10 Cepstrum properties (Problem 3)

- A real $x[n]$ has a real complex cepstrum, because $\log \vert X \vert$ is even and the unwrapped phase is odd. [L20, PS11 P1]
- Convolution becomes addition. [L20, PS11 P3]
- Minimum phase means a causal cepstrum; maximum phase means an anticausal cepstrum. [L20, PS11 P3]
- $\hat{x}[n]$ is infinitely long and decays at least as fast as $1/\vert n \vert$. [L20]
- A delay factor spreads over all n as $-n_0 (-1)^n / n$, so it is removed before computing the cepstrum. [L20, PS11 P2]
- The phase must be continuous (unwrapped) for the complex log to be well defined. [PS11 P1]
- Deconvolution works when the two parts occupy different quefrency ranges, such as causal and anticausal. [L20, PS11 P3]

### 4.11 Modeling, filter-bank and sampling properties (Problem 3)

- PSM: the normal-equation matrix is symmetric Toeplitz because $r[-m] = r[m]$. The all-pole model's zeros are all at the origin, so they don't shape $\vert H \vert$. [L21]
- Constant-Q banks give wide bands, and so high data rates, at high frequencies; the wavelet tree is critically sampled. [L23]
- Compressed sampling needs sparsity and incoherence. Uniform subsampling is coherent (identical aliases); random subsampling is incoherent (noise-like leakage about $\sqrt{m}$ below the peaks). [L24]

---

## 5. Textbook chapters to study

**Core**

- Problem 1: Ch. 2, Ch. 3, Sections 5.1–5.3 and 5.7, and Section 6.1 for multiplication counts.
- Problem 2: Sections 5.5–5.6, 7.1, 7.2.2, 7.3 (Butterworth), 7.7, 8.4–8.7, 9.2 and 4.6.1.
- Problem 3: Sections 10.2–10.3, 11.1–11.3 and Ch. 13, plus the Lecture 23–25 slides, since wavelets, compressed sampling and ML for DSP are not in the textbook.

**Skip:** Ch. 12, Section 2.10, and every row marked Skip below.

Priority: **Must** means it appeared on a midterm, in several homework sets, or in a lecture that Problem 3 lists. **Should** means one homework set, one lecture, or the formula sheet. **Skim** means background or a companion to something tested. **Skip** means no lecture, homework, exam or sheet evidence.

### Lecture map

| Lecture | Topic | Exam problem | Textbook |
|---|---|---|---|
| 1 | Convolution, LTI systems | 1 | 2.3–2.4 |
| 2 | Frequency response, DTFT properties, z-transform | 1 | 2.6–2.9, 3.1 |
| 3 | ROC, poles and zeros, stability | 1 | 3.1–3.2, 2.4 |
| 4 | Practical filters, FIR cost, recursive FIR | 1 | 2.5, 6.1 |
| 5 | IIR filters, impulse response, partial fractions, design goals | 1 | 3.3, 5.2 |
| 6 | Phase, fractional delay, phase delay | 1 | 5.1 |
| 7 | Linear phase, group delay | 1 | 5.1, 5.7 |
| 8 | Types I–IV, effect of a zero | 1 | 5.7, 5.3 |
| 9 | Pole-zero geometry, limits of rational filters | 1 | 5.3 |
| 10 | All-pass filters | 2 | 5.5 |
| 11 | Real coefficients, filter specs, FIR versus IIR | 2 | 5.5, 7.1 |
| 12 | Optimal FIR design, the cosine-polynomial trick | 2 | 7.7 |
| 13 | Polynomial approximation, alternation theorem, weighting | 2 | 7.7 |
| 14 | Parks–McClellan order; IIR design with BLT and Butterworth | 2 | 7.7, 7.2.2, 7.3 |
| 15 | DFT, sampling the DTFT, circular flip and shift | 2 | 8.4–8.6 |
| 16 | Circular convolution, wraparound, plotting with the DFT | 2 | 8.6–8.7 |
| 17 | FFT principle, downsampling by 2 | 2 | 9.2, 4.6.1 |
| 18 | FFT butterflies and cost | 2 | 9.2 |
| 19 | TDFT, discrete TDFT, FBS and GFBS | 3 | 10.2–10.3 |
| 20 | Cepstrum, blind deconvolution | 3 | 13 |
| 21 | Parametric signal modeling | 3 | 11.1–11.3 |
| 22 | DCT, multidimensional DSP | not listed | 8.8 |
| 23 | Generalized TDFT, constant-Q banks, wavelets | 3 | slides only |
| 24 | Compressed sampling | 3 | slides only |
| 25 | ML for DSP (adaptive STFT), final exam details | 3 | slides only |

### Ch. 2 Discrete-Time Signals and Systems (Problem 1)

| Section | What to study | Where it showed up | Priority |
|---|---|---|---|
| 2.1 | Signal operations: shift, reversal, x[2n] | PS01 2.21 | Should |
| 2.2.1–2.2.5 | Memoryless, linear, time-invariant, causal, stable | L1, L3; throughout | Must |
| 2.3 | LTI systems and convolution | L1, PS01 2.29, 2.30 | Must |
| 2.4 | LTI properties: cascade, parallel, stability, causality | L1, L3, PS01 2.30, PS02 2.37 | Must |
| 2.5 | Linear constant-coefficient difference equations | L4, L5, MT1 1A, 1B; PS04 3.44 | Must |
| 2.6.1 | Eigenfunctions and frequency response | L1, L2, MT1 2A, MT2 1C, PS01 2.62, PS02 2.41 | Must |
| 2.6.2 | Suddenly applied exponentials (steady state vs transient) | MT1 3b says steady state | Skim |
| 2.7 | DTFT representation, ideal lowpass, convergence | L3, PS02 2.37, 2.45 | Must |
| 2.8 | Symmetry properties of the DTFT | L5, PS04 2.55, PS11 P1 | Must |
| 2.9.1–2.9.7 | DTFT theorems incl. Parseval and windowing | L2, PS04 2.55, PS05 5.25 | Must |
| 2.10 | Random signals | none | Skip |

### Ch. 3 The z-Transform (Problem 1)

| Section | What to study | Where it showed up | Priority |
|---|---|---|---|
| 3.1 | Definition and common pairs | L2, L3; everywhere | Must |
| 3.2 | ROC properties | L3, MT1 1D, MT2 1A, PS03 | Must |
| 3.3.1–3.3.2 | Inverse by inspection and partial fractions (distinct poles) | L5, PS03 3.21, 3.30 | Must |
| 3.3.3 | Power series (FIR filter as a polynomial) | MT1 1D | Should |
| 3.4.1–3.4.8 | Properties incl. multiplication by an exponential | L3, PS03 3.37, PS05 5.25b, PS09 8.34 | Must |
| 3.5 | z-transforms and LTI systems | L4, L5, MT1, MT2, PS03 | Must |
| 3.6 | Unilateral z-transform | none | Skip |

### Ch. 4 Sampling of Continuous-Time Signals (Problems 2 and 3)

| Section | What to study | Where it showed up | Priority |
|---|---|---|---|
| 4.1–4.2 | Periodic sampling and aliasing | L15 and L24 reviews | Should |
| 4.3–4.5 | Reconstruction, DT processing of CT signals | none | Skim |
| 4.6.1 | Downsampling by an integer M | L17, MT2 sheet, PS01 2.21c | Should |
| 4.6.2–4.6.4 | Upsampling, interpolation filters, rational rate change | Companion of the sheet item | Skim |
| 4.7–4.9 | Polyphase, A/D and D/A, noise shaping | none | Skip |

### Ch. 5 Transform Analysis of LTI Systems (Problems 1 and 2)

| Section | What to study | Where it showed up | Priority |
|---|---|---|---|
| 5.1.1–5.1.2 | Phase, group delay and their effects | L6, L7, MT1 1C, MT2 1D, PS04 5.63 | Must |
| 5.2.1 | Stability and causality from H(z) | L3, MT2 1A, PS03 | Must |
| 5.2.2 | Inverse systems | PS03 3.30b | Should |
| 5.2.3 | Impulse response of rational H(z); FIR vs IIR | L4, L5, MT1 1A, 1B; sheet | Must |
| 5.3.1–5.3.2 | Frequency response from poles and zeros | L8, L9, MT1 Problem 3, PS05 5.28 | Must |
| 5.4 | Magnitude and phase relationship | none | Skim |
| 5.5 | All-pass systems | L10, L11, PS02 2.41, PS05 5.28c | Must |
| 5.6.1, 5.6.3 | Minimum phase and the min-phase/all-pass decomposition | Needed for Ch. 13 (L20, PS11) | Should |
| 5.7.1–5.7.3 | Linear and generalized linear phase, Types I–IV | L7, L8, MT1 1C, MT2 3B, PS05, PS06 | Must |
| 5.7.4 | Linear-phase FIR vs minimum phase | none | Skim |

### Ch. 6 Structures for Discrete-Time Systems (Problem 1)

| Section | What to study | Where it showed up | Priority |
|---|---|---|---|
| 6.1 | Block diagrams; counting multiplications per output | L4, L5, MT1 1A, MT2 1B | Should |
| 6.3.1, 6.5.1, 6.5.3 | Direct forms; FIR direct form; linear-phase FIR structure | Multiplication counts | Skim |
| 6.2, 6.4, 6.6–6.10 | Flow graphs, transposed forms, lattices, quantization | none | Skip |

### Ch. 7 Filter Design Techniques (Problem 2)

| Section | What to study | Where it showed up | Priority |
|---|---|---|---|
| 7.1 | Filter specifications | L11, L12, PS07 | Must |
| 7.2.2 | Bilinear transformation | L14, MT2 sheet | Must |
| 7.3 | Butterworth filters (the analog design used with the BLT) | L14 | Should |
| 7.2.1, 7.4 | Impulse invariance; frequency transformations | none | Skim |
| 7.5–7.6 | Window method and Kaiser window | none | Skim |
| 7.7.1–7.7.4 | Optimum minimax FIR, alternation theorem, Parks–McClellan | L12, L13, L14, PS07, MT2 2B, sheet | Must |
| 7.8–7.9 | Equiripple examples; IIR vs FIR comments | L11, sheet FIR and IIR definitions | Skim |
| 7.10 | Upsampling filter design | none | Skip |

### Ch. 8 The Discrete Fourier Transform (Problem 2)

| Section | What to study | Where it showed up | Priority |
|---|---|---|---|
| 8.1–8.2 | Discrete Fourier series and its properties | Foundation for 8.4 | Skim |
| 8.3 | Fourier transform of periodic signals | Sheet pair, MT2 3A | Should |
| 8.4 | Sampling the DTFT and time aliasing | L15, L16, PS08 8.7, 8.8, 8.32; PS09 8.30 | Must |
| 8.5 | DFT of finite-length sequences | L15, MT2 2C, PS08, PS09 | Must |
| 8.6.1–8.6.6 | DFT properties: circular shift, flip, duality, symmetry, circular convolution | L15, L16, MT2 2D, PS08 8.10, PS09 8.30, 8.34 | Must |
| 8.7.1–8.7.2 | Linear convolution with the DFT; circular as aliased linear | L16, PS09 8.30 | Must |
| 8.7.3 | Block convolution: overlap-add and overlap-save | none | Should |
| 8.8 | Discrete cosine transform | L22 (not on the Problem 3 list) | Skim |

### Ch. 9 Computation of the DFT (Problem 2)

| Section | What to study | Where it showed up | Priority |
|---|---|---|---|
| 9.1 | Direct computation cost | L16, L17 | Should |
| 9.2 | Decimation-in-time FFT: butterflies, twiddle factors, cost | L17, L18 (two full lectures, not yet tested) | Must |
| 9.3–9.6 | Decimation in frequency, other FFTs, Goertzel, chirp | none | Skip |

### Ch. 10 Fourier Analysis of Signals Using the DFT (Problem 3)

| Section | What to study | Where it showed up | Priority |
|---|---|---|---|
| 10.1–10.2 | DFT analysis of sinusoids; window effects and resolution | L19 (4π/N_w example), PS10 P3 | Must |
| 10.3.1–10.3.3, 10.3.7 | TDFT: definition, invertibility, filter-bank views, window effect | L19, L25, PS10 P1–P5 | Must |
| 10.3.4–10.3.5 | Sampling in time and frequency; overlap-add | L19 (discrete TDFT, FBS, GFBS) | Should |
| 10.3.6, 10.4 | TDFT-based processing; spectrogram examples | L19, L25 | Skim |
| 10.5–10.6 | Periodogram and spectrum estimation | none | Skip |

### Ch. 11 Parametric Signal Modeling (Problem 3)

| Section | What to study | Where it showed up | Priority |
|---|---|---|---|
| 11.1.1–11.1.2 | All-pole model, least-squares inverse model | L21 | Must |
| 11.2, 11.3.1 | Autocorrelation matching, gain G, autocorrelation method (normal equations) | L21 (derivation slides crossed out) | Should |
| 11.4–11.5 | Model order, all-pole spectrum analysis | L21 motivation only | Skim |
| 11.6–11.7 | Levinson–Durbin recursion, lattice filters | none | Skip |

### Ch. 12 and Ch. 13

Ch. 12 (Hilbert transforms): no evidence. Skip.

| Section | What to study | Where it showed up | Priority |
|---|---|---|---|
| 13.1–13.2 | Real and complex cepstrum | L20, PS11 | Must |
| 13.3 | Properties of the complex log | L20, PS11 P1 | Must |
| 13.4 | Alternative expressions | none | Skim |
| 13.5.1 | Exponential sequences (formula crossed out in L20; properties kept) | L20 slide 5, PS11 P2 | Should |
| 13.5.2 | Minimum- and maximum-phase sequences | L20, PS11 P3 | Must |
| 13.5.3 | Real vs complex cepstrum | none | Skim |
| 13.6–13.7 | Computation methods, phase unwrapping, polynomial roots | Crossed out in L20 | Skim |
| 13.8 | Deconvolution: min-phase/all-pass, min/max phase | L20, PS11 P3 | Must |
| 13.9–13.10 | Multipath model, speech | none | Skip |

### Not in the textbook (Problem 3)

| Topic | Source | Priority |
|---|---|---|
| Generalized TDFT, constant-Q banks, wavelet transform | Lecture 23 slides | Must |
| Compressed sampling | Lecture 24 notes and tutorial deck | Must |
| ML for DSP (adaptive STFT) | Lecture 25 tutorial deck | Must |
| Multidimensional DSP | Lecture 22 slides | Skim |

---

## 6. Traps in the official solutions and slides

**MT1 2D: a sinc whose cutoff is above π.** For integer $n \ne 0$, $\sin(4.5\pi n) = \sin(0.5\pi n)$, but at $n = 0$ the sinc equals its cutoff over $\pi$, which is 4.5, not 0.5. So

$$
\frac{\sin(4.5\pi n)}{\pi n} = \frac{\sin(0.5\pi n)}{\pi n} + 4\delta[n] \qquad H_G(e^{j\omega}) = 4 + H_{lp}(e^{j\omega})
$$

In general, $\frac{\sin\left((\omega_c + 2\pi k)n\right)}{\pi n} = \frac{\sin(\omega_c n)}{\pi n} + 2k\delta[n]$. The gain of G is 5 for $\vert\omega\vert \lt 0.5\pi$ and 4 elsewhere, so the 0.8π sinusoid is not removed. With $H_F(e^{j0.8\pi}) = 2\sin(0.4\pi) e^{j0.1\pi}$, the output is $y_G[n] = 8\sin(0.4\pi) \sin(0.8\pi n + 0.15\pi) \approx 7.61 \sin(0.8\pi n + 0.15\pi)$, not 0. If this comes up again, show the $n = 0$ check.

**MT2 1C: an eigenfunction answer that needs the right ROC.** The poles of $1 + 2z^{-1} + 3z^{-2}$ are $-1 \pm j\sqrt{2}$, with $\vert z \vert = \sqrt{3} \gt 1$. The answer $1.5(-1)^n$ holds only if the ROC contains the unit circle, which means $\vert z \vert \lt \sqrt{3}$: an anticausal, stable system. A causal version would be unstable and would have no frequency response.

**MT2 2A: the N-point definition.** Under the sheet's definition, 5-point but not 4-point only requires support in $0 \le n \le 4$ and $x[4] \ne 0$; $x[0]$ may be zero. The solution's example, $\delta[n] + \delta[n-4]$, is still a valid answer.

**PS04 2.55c: phase of a symmetric signal.** $\arg X(e^{j\omega}) = -2\omega$ only where the real amplitude $G(e^{j\omega})$ is positive. Where it is negative, add $\pi$. The group delay is 2 either way.

**Lecture 14: the Butterworth numerator.** The slide writes $H_B(s) = (-\omega_c)^N / \prod_k (s - s_k)$. With the left-half-plane poles, that gives $H_B(0) = (-1)^N$: a DC gain of $-1$ when N is odd. The magnitude, and so the design, is unaffected. For unit DC gain use $\omega_c^N$, as in Section 2.3.

**Lecture 22: the DCT-2 inverse.** The slide's inverse has the factor $1/(M - 1)$, copied from DCT-1. The exact inverse uses $1/M$, as in Section 3.7; I checked this numerically.

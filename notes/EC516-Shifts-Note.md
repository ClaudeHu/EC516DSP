# EC 516 Final: Shifts

A companion to `EC516-Final-Study-Note.md`, `EC516-Filters-Note.md` and `EC516-Integrals-and-Derivatives.md`. It gathers every kind of shift the final can use: delays and advances in time, shifts in frequency, circular shifts in the DFT, moves of poles and zeros in the z-plane, and the shifts hidden inside downsampling, the FFT, the TDFT, the cepstrum, 2-D signals, the DCT and filter design. It is built from the lecture notes and slides (mainly Lectures 1, 2, 6, 15–20, 22 and 23), the PS01–PS11 solutions, the Midterm 1 and Midterm 2 solutions and the final formula sheet.

**Tags**, as in the other notes:

- MT1 or MT2: used in a midterm solution. Review these first.
- L: shown in that lecture.
- PS: used in a homework solution.
- Sheet: printed on the final formula sheet.
- Text: textbook only (Oppenheim and Schafer, 3rd edition). Lowest priority.
- Derived: not written anywhere in the course, but one or two lines from something that is.

Every formula, table entry and worked answer in this note was checked numerically.

**Notation.** "Delay by $n_0$" means $x[n - n_0]$ with $n_0 \gt 0$: the signal moves right. "Advance" means it moves left. $\langle n \rangle_N$ is n modulo N, which the textbook writes with double parentheses, and $W_N = e^{-j2\pi/N}$. Filters are causal unless a problem says otherwise [L4].

**Contents**

0. Where shifts show up on the final
1. Shifting a sequence
2. Shifts and the DTFT
3. Shifts and the z-transform
4. Shifts and the DFT: everything is circular
5. Shifts around downsampling and upsampling
6. Shifts in the TDFT
7. Shifts in the cepstrum, PSM, 2-D signals and the DCT
8. Shifts in filter design
9. If you see this, do that
10. Practice problems with answers
11. Traps

## The short version

1. Substitute, don't guess: $x[n_0 - n]$ is $x[-n]$ delayed by $n_0$. Flip first, then shift right [PS01 2.21].
2. A delay is a linear phase: $x[n - n_0] \longleftrightarrow e^{-j\omega n_0} X(e^{j\omega})$. The magnitude is unchanged and the group delay grows by $n_0$ [Sheet, L2].
3. A frequency shift is a modulation: $e^{j\omega_0 n} x[n] \longleftrightarrow X(e^{j(\omega - \omega_0)})$. Multiplying by $(-1)^n$ shifts by π and swaps lowpass and highpass [Sheet, PS05 5.25, MT2 3B].
4. Shifts add under convolution, $x[n - n_1] \ast h[n - n_2] = y[n - n_1 - n_2]$, but not under multiplication [L1].
5. In the z-domain, $z^{-n_0}$ adds poles or zeros only at $z = 0$ and $z = \infty$, so the ROC can change only there. Advancing a causal signal costs it its causality [Sheet, PS03 3.37, PS03 3.40].
6. $z_0^n x[n] \longleftrightarrow X(z/z_0)$ moves every pole and zero: $(-1)^n$ reflects them through the origin and $e^{j\omega_0 n}$ rotates them by $\omega_0$ [PS05 5.25b, MT1 3].
7. The DFT shifts circularly: $x[\langle n - m \rangle_N] \longleftrightarrow W_N^{km} X[k]$ rotates right by m, and $e^{j2\pi k_0 n/N} x[n] \longleftrightarrow X[\langle k - k_0 \rangle_N]$ [L15, MT2 2D, PS08 8.10].
8. Sampling makes shifted copies: in time when you sample a DTFT, $\sum_r x[n + rN]$, and in frequency when you downsample [L15, L16, L17, Sheet].
9. Shifts and downsampling don't commute. A delay of M before downsampling by M is a delay of 1 after; a delay of 1 before downsampling by 2 picks the odd samples. The FFT's twiddle factor is that one-sample shift [L17, L18].
10. In the TDFT, $x[n - n_0]$ gives $X_w[n - n_0, \omega)$ with no phase factor, and each row is the window's filter shifted in frequency to $\omega_0$ [Sheet, L19, PS10].
11. In the cepstrum a delay is not a shift: $\delta[n - n_0]$ spreads out as $-n_0 (-1)^n / n$. Remove the delay first, and remember that a shift can't be assigned to x or to h [L20, PS11 P2].
12. The DCT-2 hides a half-sample shift: $C(\omega) = e^{-j\omega/2} \mathrm{DTFT} \lbrace x[n] + x[-n-1] \rbrace$ [L22].

---

## 0. Where shifts show up on the final

### 0.1 Exam evidence

| Part | What was shifted | Answer |
|---|---|---|
| MT1 1C | a constant group delay of 2.5 is a symmetric $h[n]$ centered at 2.5 | $h[n] = \tfrac{1}{6}\left(u[n] - u[n-6]\right)$ |
| MT1 2B | a step minus the delayed step | $u[n] - u[n-1] = \delta[n]$ |
| MT1 3 | a 4-point rectangle multiplied by $(-1)^n$ | its zeros $j$, $-1$, $-j$ reflect through the origin to $-j$, $1$, $j$ |
| MT2 1A | the $x[n-1]$ term in a difference equation | a delayed copy: $h[n] = (0.5)^n u[n] + (0.5)^{n-1} u[n-1]$ |
| MT2 2D | the DFT phase factor $e^{-j2\pi k/4}$ | a circular shift right by 1: $[1, 2, 3, 4]$ becomes $[4, 1, 2, 3]$ |
| MT2 3B | $H(e^{j(\omega - \pi)})$ | $(-1)^n h[n]$: a Type II lowpass becomes a Type IV highpass |

Taught but not yet tested, so worth practice: the TDFT shift property and its row filters, the cepstrum of a delay and the shift ambiguity, shifts around downsampling and in the FFT, the ROC after a shift, the 2-D shift property, and the DCT's half-sample shift. In the mock finals, Mock 2 2B, 2C and 2D, Mock 4 1D and 3A, Mock 5 1A and 2A, and Mock 1 3A drill shifts.

### 0.2 What the sheet gives you

- DTFT properties: the time shift $x[n - n_0] \longleftrightarrow e^{-j\omega n_0} X(e^{j\omega})$, the frequency shift $e^{j\omega_0 n} x[n] \longleftrightarrow X(e^{j(\omega - \omega_0)})$ and the flip $x[-n] \longleftrightarrow X(e^{-j\omega})$.
- DTFT pairs: $\delta[n - n_0] \longleftrightarrow e^{-j\omega n_0}$ and $e^{j\omega_0 n} \longleftrightarrow 2\pi \sum_{k} \delta(\omega - \omega_0 - 2\pi k)$.
- z-transform properties: $x[n - n_0] \longleftrightarrow z^{-n_0} X(z)$ and $x[-n] \longleftrightarrow X(z^{-1})$, with nothing about the ROC.
- Downsampling by M, $Y(e^{j\omega}) = \frac{1}{M} \sum_{k=0}^{M-1} X(e^{j(\omega/M - 2\pi k/M)})$: a sum of shifted copies.
- Page 3: the TDFT definition, which uses $x[n + m]$, its filter form $x[n] \ast w[-n] e^{j\omega n}$, and 2-D convolution, which uses $x[n - k, m - p]$.

**Not on the sheet, so memorize:** the DFT's circular shift and modulation; how a shift changes the ROC; $z_0^n x[n] \longleftrightarrow X(z/z_0)$; the fractional delay; the TDFT shift property; the 2-D shift property; the DCT-2 relation; the cepstrum of a delay.

---

## 1. Shifting a sequence

### 1.1 Reading x[an + b]

[PS01 2.21, L17]

To see where the sample $x[m]$ lands, set the argument equal to m and solve for n. PS01 2.21's signal is $x[n] = 1$ for $-1 \le n \le 3$ and $x[4] = 0.5$.

| Expression | What it does | Result for PS01 2.21's x[n] |
|---|---|---|
| $x[n - 2]$ | delay by 2 | 1 for $1 \le n \le 5$, and 0.5 at $n = 6$ |
| $x[4 - n]$ | flip, then delay by 4 | 1 for $1 \le n \le 5$, and 0.5 at $n = 0$ |
| $x[2n]$ | keep the even samples | 1 at $n = 0$ and $n = 1$, and 0.5 at $n = 2$ |
| $x[n - 1] \delta[n - 3]$ | keep one sample of $x[n-1]$ | $x[2] \delta[n - 3] = \delta[n - 3]$ |

**Order of operations** [PS01 2.21b, Derived]

- $x[n_0 - n] = x[-(n - n_0)]$: flip first, then delay by $n_0$. Equivalently, advance by $n_0$ first, then flip.
- Delaying first and then flipping gives $x[-n - n_0]$, a different signal.
- $x[2n - 2] = x[2(n - 1)]$: downsample, then delay by 1. But $x[2n - 1]$ is not a shift of $x[2n]$; it is the odd samples (Section 5.2).

### 1.2 Time invariance

[L1, PS01 2.29, PS01 2.30]

A system is time-invariant if $x[n - n_0]$ always produces $y[n - n_0]$. For an LTI system, $\delta[n - k]$ produces $h[n - k]$, so the output is a sum of shifted, scaled copies of the impulse response, which Lecture 1 calls a sum of echoes:

$$
y[n] = \sum_{k=-\infty}^{\infty} x[k] h[n - k] \qquad x[n] \ast \delta[n - n_0] = x[n - n_0]
$$

**Shifts add under convolution** [L1]

$$
y[n] = x[n] \ast h[n] \quad \Longrightarrow \quad x[n - n_1] \ast h[n - n_2] = y[n - n_1 - n_2]
$$

- Lecture 1's examples: $x[n-3] \ast h[n+3] = y[n]$ and $x[n-7] \ast h[n+5] = y[n-2]$.
- Equal shifts on both: $x[n - n_0] \ast h[n - n_0] = y[n - 2n_0]$. Multiplication is different: $x[n - n_0] h[n - n_0] = g[n - n_0]$ when $g[n] = x[n] h[n]$.
- The support of a convolution starts at the sum of the start indices and ends at the sum of the end indices [PS09 8.30].
- PS01 2.29: the input $u[n-4]$ gives the delayed step response $s[n-4]$, so $u[n] - u[n-4]$ gives $s[n] - s[n-4] = [1, 2, 3, 4, 1, -2, -3, -4, -2]$ starting at $n = 0$.
- PS01 2.30: the intermediate signal $w[n] = \delta[n] + \delta[n-2]$ goes through $h_2[n]$, which is 1 for $-3 \le n \le 0$, so the output is two shifted copies, $h_2[n] + h_2[n-2] = [1, 1, 2, 2, 1, 1]$ on $-3 \le n \le 2$.

**Testing for time invariance** [Text 2.2.3, Derived]. Feed in $x[n - n_0]$ and compare the result with $y[n - n_0]$.

| System | Time-invariant? | Why |
|---|---|---|
| $y[n] = x[n - n_0]$ | yes | a delay is LTI, with $h[n] = \delta[n - n_0]$ |
| $y[n] = x[2n]$ | no | the input $x[n-1]$ gives $x[2n-1]$, but $y[n-1] = x[2n-2]$ |
| $y[n] = x[-n]$ | no | the input $x[n - n_0]$ gives $x[-n - n_0]$, but $y[n - n_0] = x[-n + n_0]$ |
| $y[n] = e^{j\omega_0 n} x[n]$ or $n x[n]$ | no | the multiplier depends on n |
| upsampling by L | no | a delay of 1 comes out as a delay of L |
| one TDFT row, $X_w[n, \omega_0)$ as a function of n | yes | it is a convolution with $w[-n] e^{j\omega_0 n}$ |

### 1.3 A delay as a filter

[Sheet, L2, L3, L4, L6, MT1 1B, MT1 1D, PS04 5.63]

$$
h[n] = \delta[n - n_d] \longleftrightarrow e^{-j\omega n_d} \qquad H(z) = z^{-n_d} \qquad \tau_g = \tau_p = n_d
$$

- The magnitude is 1 at every frequency, the phase is $-\omega n_d$, and $z^{-n_d}$ puts $n_d$ poles at the origin.
- On a sinusoid a delay is a phase shift: $\cos\left(\omega_0 (n - n_d)\right) = \cos(\omega_0 n - \omega_0 n_d)$. Read backward, a phase θ at $\omega_0$ is a delay of $-\theta/\omega_0$, the phase delay [L2].
- A delayed exponential only picks up a constant, $e^{j\omega_0 (n - n_0)} = e^{-j\omega_0 n_0} e^{j\omega_0 n}$, which is why exponentials are eigenfunctions.
- Delay and subtract: $1 - z^{-N}$ has its zeros at $e^{j2\pi k/N}$, so it removes every signal that repeats every N samples. It is the numerator of every recursive moving sum, such as $y[n] = y[n-1] + x[n] - x[n-4]$ [L3, L4, MT1 1B, MT1 1D].
- **Fractional delay** [L6]. Delaying by a real $t_0$ means sampling the bandlimited envelope $x_e(t - t_0)$ at the integers:

$$
x_{t_0}[n] = x_e(n - t_0) \longleftrightarrow e^{-j\omega t_0} X(e^{j\omega}) \text{ for } \vert\omega\vert \lt \pi \qquad h[n] = \frac{\sin\left(\pi(n - t_0)\right)}{\pi(n - t_0)}
$$

  For a non-integer $t_0$ this filter is not FIR, not causal and not BIBO stable, because the sinc decays only like $1/n$ [Derived]. Mock 5 1A practices this.
- **Envelope and carrier** [PS04 5.63]. For a narrowband input $s[n] \cos(\omega_0 n)$, the group delay shifts the envelope and the phase delay shifts the carrier:

$$
y[n] \approx \left\vert H(e^{j\omega_0}) \right\vert s\left[n - \tau_g(\omega_0)\right] \cos\left(\omega_0 \left(n - \tau_p(\omega_0)\right)\right)
$$

  A pure constant phase $-\phi_0$ (for $\omega \gt 0$) leaves the envelope where it was and only moves the carrier: $y[n] = s[n] \cos(\omega_0 n - \phi_0)$.

---

## 2. Shifts and the DTFT

### 2.1 Time shift

[Sheet, L2, PS02 2.37, PS02 2.45, PS04 2.55c]

$$
x[n - n_0] \longleftrightarrow e^{-j\omega n_0} X(e^{j\omega})
$$

- The magnitude is unchanged, the phase gains $-\omega n_0$, and the group delay grows by $n_0$.
- Spot values [Derived]: $X(e^{j0})$ is unchanged, and $X(e^{j\pi})$ is multiplied by $(-1)^{n_0}$.
- **Symmetric about $n_0$** [PS04 2.55c]. If $x[n] = g[n - n_0]$ with $g[n]$ real and even, then $X(e^{j\omega}) = G(e^{j\omega}) e^{-j\omega n_0}$ with G real, so the phase is $-\omega n_0$, plus π wherever G is negative. PS04 2.55's signal is symmetric about $n_0 = 2$.
- **Shifted rectangle** [L2, Derived]

$$
u[n - n_0] - u[n - n_0 - N] \longleftrightarrow e^{-j\omega\left(n_0 + (N-1)/2\right)} \frac{\sin(\omega N/2)}{\sin(\omega/2)}
$$

- **Delayed ideal filter** [Sheet, PS02 2.37, PS02 2.45]

$$
\frac{\sin\left(\omega_c (n - n_d)\right)}{\pi (n - n_d)} \longleftrightarrow e^{-j\omega n_d} \text{ for } \vert\omega\vert \lt \omega_c \text{ and } 0 \text{ for } \omega_c \lt \vert\omega\vert \le \pi
$$

### 2.2 Frequency shift (modulation)

[Sheet, L2, PS05 5.25a, MT2 3B]

$$
e^{j\omega_0 n} x[n] \longleftrightarrow X(e^{j(\omega - \omega_0)})
$$

- The spectrum moves right by $\omega_0$: whatever was at $\omega = 0$ is now at $\omega_0$. Frequencies only matter mod $2\pi$.
- $(-1)^n = e^{j\pi n}$ is a shift by π. An ideal lowpass with cutoff π/4 becomes a highpass on $3\pi/4 \le \vert\omega\vert \le \pi$ [PS05 5.25a]. A Type II lowpass becomes a Type IV highpass [MT2 3B].
- The sheet's pair $e^{j\omega_0 n} \longleftrightarrow 2\pi \sum_k \delta(\omega - \omega_0 - 2\pi k)$ is the constant 1's impulse train, shifted to $\omega_0$.
- **Real modulation makes two copies** [Derived]

$$
\cos(\omega_0 n) x[n] \longleftrightarrow \tfrac{1}{2} X(e^{j(\omega - \omega_0)}) + \tfrac{1}{2} X(e^{j(\omega + \omega_0)})
$$

- **Frequency-shifted rectangle** [L2; main note, Section 1.1]

$$
\sum_{n=0}^{N-1} e^{j\omega_0 n} e^{-j\omega n} = e^{-j(\omega - \omega_0)(N-1)/2} \frac{\sin\left((\omega - \omega_0)N/2\right)}{\sin\left((\omega - \omega_0)/2\right)}
$$

### 2.3 Combining shifts

[Derived from the sheet]

| Signal | DTFT |
|---|---|
| $x[-n + n_0]$, flip then delay | $e^{-j\omega n_0} X(e^{-j\omega})$ |
| $x[-n - n_0]$, flip then advance | $e^{j\omega n_0} X(e^{-j\omega})$ |
| $e^{j\omega_0 (n - n_0)} x[n - n_0]$, modulate then delay | $e^{-j\omega n_0} X(e^{j(\omega - \omega_0)})$ |
| $e^{j\omega_0 n} x[n - n_0]$, delay then modulate | $e^{-j(\omega - \omega_0) n_0} X(e^{j(\omega - \omega_0)})$ |

The last two differ by the constant $e^{j\omega_0 n_0}$. To check which one you have, evaluate at $\omega = \omega_0$: delay-then-modulate gives exactly $X(e^{j0})$.

### 2.4 A constant phase shift is not a delay

[L7, PS04 5.63, PS06 5.46]

Generalized linear phase, $H(e^{j\omega}) = A(e^{j\omega}) e^{-j\alpha\omega + j\beta}$, delays the envelope by α at every frequency, but the constant β (for example $\beta = \pi/2$ in the antisymmetric types) turns the same angle into a different delay at each frequency:

$$
\tau_g(\omega) = \alpha \qquad \tau_p(\omega) = \alpha - \frac{\beta}{\omega}
$$

Only a phase line through the origin is a pure delay.

---

## 3. Shifts and the z-transform

### 3.1 Delay and advance

[Sheet, L3, L5, MT2 1A, PS03 3.37, PS03 3.40, Text 3.4.2]

$$
x[n - n_0] \longleftrightarrow z^{-n_0} X(z) \qquad \text{same ROC, except possibly at } z = 0 \text{ or } z = \infty
$$

- A delay, $n_0 \gt 0$, puts $n_0$ poles at $z = 0$, cancelling any zeros that X already had there first, and $n_0$ zeros at $z = \infty$. An advance does the opposite.
- **Read the ROC's ends off the sequence.** A nonzero sample at some $n \gt 0$ means a pole at $z = 0$, so the ROC excludes 0. A nonzero sample at some $n \lt 0$ means a pole at $z = \infty$, so the ROC excludes ∞ and the sequence is not causal.
- **Poles at the origin.** A finite or left-sided sequence whose last nonzero sample is at $n_e \gt 0$ has exactly $n_e$ poles at $z = 0$.
- Delaying a causal signal keeps it causal, with the same ROC $\vert z \vert \gt r$. Advancing it so that a sample lands at $n \lt 0$ changes the ROC to $r \lt \vert z \vert \lt \infty$.
- PS03 3.40:

$$
y[n] = (1/2)^{n-1} u[n+1] = 4 (1/2)^{n+1} u[n+1] \longleftrightarrow \frac{4z}{1 - 0.5 z^{-1}} \qquad 0.5 \lt \vert z \vert \lt \infty
$$

  Its system function, $H(z) = Y(z)/X(z)$ with $x[n] = u[n]$, gives $h[n] = 4\delta[n+1] - 2(0.5)^n u[n]$: stable but not causal. See Section 11 for the ROC the official solution writes.
- In a difference equation each $y[n-k]$ and $x[n-m]$ becomes $z^{-k} Y(z)$ and $z^{-m} X(z)$. MT2 1A's $x[n-1]$ term is why $h[n] = (0.5)^n u[n] + (0.5)^{n-1} u[n-1]$ contains a delayed copy.

### 3.2 Flip plus shift

[PS03 3.37, Derived]

$$
x[-n + n_0] \longleftrightarrow z^{-n_0} X(z^{-1})
$$

- Each pole or zero p moves to $1/p$, and the ROC R becomes $1/R$. Then $z^{-n_0}$ adjusts the count at the origin.
- PS03 3.37, using the official solution's reading of the figure (X(z) of a causal x[n] with one zero at $z = 0$ and poles at $-3/4$ and $\tfrac{1}{2} \pm \tfrac{1}{2}j$): $y[n] = x[-n+3]$ has poles at $-4/3$, $1 \pm j$ and one pole at $z = 0$, no finite zeros, and the ROC $0 \lt \vert z \vert \lt 4/3$. The official solution has three poles at the origin; see Section 11.

### 3.3 Moving poles and zeros: multiplication by z0^n

[PS05 5.25b, PS09 8.34, MT1 3, Text 3.4.3]

$$
z_0^n x[n] \longleftrightarrow X(z/z_0) \qquad \text{every pole and zero p moves to } z_0 p \qquad \text{the ROC scales by } \vert z_0 \vert
$$

| Multiplier | Poles and zeros | On the unit circle |
|---|---|---|
| $(-1)^n$ | reflect through the origin (rotate by π) | shift by π: lowpass and highpass swap |
| $e^{j\omega_0 n}$ | rotate by $\omega_0$ | shift by $\omega_0$ |
| $r^n$ with $r \gt 0$ | their distance from the origin is multiplied by r | $X(z/r)$ on $\vert z \vert = 1$ is X on the circle of radius $1/r$ |

- MT1 3: $(-1)^n \left(u[n] - u[n-4]\right) \longleftrightarrow \frac{1 - z^{-4}}{1 + z^{-1}}$. The rectangle's zeros $j$, $-1$ and $-j$ reflect to $-j$, $1$ and $j$, so the filter removes DC and $\omega = \pi/2$.
- PS05 5.25b: for a complex $g[n]$, $(-1)^n g[n] \longleftrightarrow G(-z)$; every pole and zero moves to the opposite side of the origin.
- PS09 8.34: sampling $X_1(z)$ at $z = \tfrac{1}{2} e^{-j2\pi k/N}$ gives the N-point DFT of $x_2[n] = 2^{\langle -n \rangle_N} x_1[\langle -n \rangle_N]$. The radius $\tfrac{1}{2}$ produces the factor $2^n$, and the minus sign in the exponent produces a circular flip.

---

## 4. Shifts and the DFT: everything is circular

### 4.1 Why circular

[L15]

The N-point DFT treats $x[n]$ as one period of $x[n]$ repeated every N. Lecture 15's recipe: repeat x every N, shift or flip the periodic signal, then keep the first period, $0 \le n \le N - 1$. A linear shift $x[n - m]$ of an N-point signal is not an N-point signal, so it has no N-point DFT of its own.

### 4.2 Circular shift, modulation and flip

[L15, MT2 2D, PS08 8.10; the last pair is Derived]

$$
x[\langle n - m \rangle_N] \longleftrightarrow W_N^{km} X[k] = e^{-j2\pi km/N} X[k] \qquad e^{j2\pi k_0 n/N} x[n] \longleftrightarrow X[\langle k - k_0 \rangle_N]
$$

$$
x[\langle -n \rangle_N] \longleftrightarrow X[\langle -k \rangle_N] \qquad x[N - 1 - n] \longleftrightarrow e^{j2\pi k/N} X[\langle -k \rangle_N]
$$

- Apply the first pair by rotating right by m: the last m samples wrap around to the front. Take m mod N; a negative m rotates left.
- The circular flip keeps $x[0]$ in place and reverses the rest: $[a, b, c]$ becomes $[a, c, b]$ [L15].
- $x[N - 1 - n]$, the reversal inside the window, is a circular flip followed by an advance of 1. For real x, $X[\langle -k \rangle_N] = X^{\ast}[k]$, so its DFT is $e^{j2\pi k/N} X^{\ast}[k]$ [Derived].

**Worked on $x = [1, 2, 3, 4]$** [MT2 2D, Derived]

| 4-point DFT | Signal |
|---|---|
| $e^{-j2\pi k/4} X[k]$ | $[4, 1, 2, 3]$, a right rotation by 1 (MT2 2D) |
| $e^{j2\pi k/4} X[k]$ | $[2, 3, 4, 1]$, a left rotation by 1 |
| $(-1)^k X[k]$ | $[3, 4, 1, 2]$, a rotation by $N/2$ |
| $X[\langle -k \rangle_4]$ | $[1, 4, 3, 2]$, the circular flip |
| $X[\langle k - 1 \rangle_4]$ | $j^n x[n] = [1, 2j, -3, -4j]$ |

**More facts**

- PS08 8.10: two 8-point signals related by a shift of 4 have $X_2[k] = e^{-j\pi k} X_1[k] = (-1)^k X_1[k]$.
- For even N, $(-1)^n x[n] \longleftrightarrow X[\langle k - N/2 \rangle_N]$ [Derived].
- A circular shift never changes $\vert X[k] \vert$ [Derived].
- Pairs [MT2 2C, PS08 8.6c]: $\delta[n - m] \longleftrightarrow W_N^{km}$ for $0 \le m \le N-1$, and $e^{j2\pi k_0 n/N} \longleftrightarrow N\delta[k - \langle k_0 \rangle_N]$ for any integer $k_0$.
- Only whole-bin shifts re-index X[k]. Multiplying by $e^{j\omega_0 n}$ with $\omega_0$ not a multiple of $2\pi/N$ gives the samples of $X(e^{j(\omega - \omega_0)})$ at $\omega = 2\pi k/N$, which are new values, not a rearrangement of X[k] [Derived].

### 4.3 Linear shift versus circular shift

[L15, L16, Derived]

- Sampling the DTFT of the linearly shifted signal gives the circular shift: $e^{-j\omega m} X(e^{j\omega})$ at $\omega = 2\pi k/N$ is $W_N^{km} X[k]$, whose inverse DFT is $x[\langle n - m \rangle_N]$.
- A linear shift needs room: if the shifted signal still fits in $0 \le n \le N - 1$, the two agree. Otherwise use a DFT at least as long as the shifted signal's support.

### 4.4 Sampling a DTFT adds shifted copies in time

[L15, L16, PS08 8.7, PS08 8.8, PS09 8.30]

$$
\tilde{x}[n] = \sum_{r=-\infty}^{\infty} x[n + rN] \qquad 0 \le n \le N - 1
$$

- PS08 8.7: six ones sampled with $N = 4$ give $[2, 2, 1, 1]$.
- PS08 8.8: $(0.5)^n u[n]$ with $N = 10$ gives $\frac{1024}{1023} (0.5)^n$.
- Circular convolution is linear convolution plus shifted copies, $\sum_r y[n + rN]$. PS09 8.30: the linear convolution lives on $39 \le n \le 62$, so the 32-point circular convolution is $y[n + 32]$ for $7 \le n \le 30$ and 0 elsewhere.

### 4.5 The FFT's twiddle factor is a one-sample shift

[L17, L18]

- Decimation in time splits $x[n]$ into $g[n] = x[2n]$ and $h[n] = x[2n+1]$. The odd samples are x advanced by one, $p[n] = x[n+1]$, then downsampled by 2.
- Putting them back takes the opposite shift, a delay of one sample:

$$
X(e^{j\omega}) = G(e^{j2\omega}) + e^{-j\omega} H(e^{j2\omega})
$$

- Sampling at $\omega = 2\pi k/N$ turns $e^{-j\omega}$ into the twiddle factor $W_N^k$:

$$
X[k] = G[k] + W_N^k H[k] \qquad X[k + N/2] = G[k] - W_N^k H[k] \qquad k = 0, 1, \ldots, N/2 - 1
$$

- The second formula is a shift in k by $N/2$: G and H repeat every $N/2$, and $W_N^{k + N/2} = -W_N^k$ [L18].

---

## 5. Shifts around downsampling and upsampling

### 5.1 Downsampling makes shifted copies

[Sheet, L17]

$$
y[n] = x[nM] \longleftrightarrow Y(e^{j\omega}) = \frac{1}{M} \sum_{k=0}^{M-1} X(e^{j(\omega/M - 2\pi k/M)})
$$

Lecture 17 derives $M = 2$ by multiplying by the impulse train $\tfrac{1}{2}\left(1 + (-1)^n\right)$, and the $(-1)^n$ is a shift by π:

$$
q[n] = \tfrac{1}{2}\left(x[n] + (-1)^n x[n]\right) \longleftrightarrow \tfrac{1}{2}\left(X(e^{j\omega}) + X(e^{j(\omega - \pi)})\right)
$$

$$
r[n] = x[2n] = q[2n] \longleftrightarrow R(e^{j\omega}) = Q(e^{j\omega/2}) = \tfrac{1}{2}\left(X(e^{j\omega/2}) + X(e^{j(\omega/2 - \pi)})\right)
$$

Aliasing is overlap between the shifted copies. There is none if $X(e^{j\omega}) = 0$ for $\pi/M \le \vert\omega\vert \le \pi$.

### 5.2 Shifting before or after

[L17, Derived]

- A delay of qM before downsampling by M is a delay of q after: $x[2(n - 1)] = x[2n - 2]$.
- Any other delay picks a different set of samples, so the downsampler is not time-invariant. Lecture 17's odd samples come from advancing by 1 and then downsampling by 2:

$$
x[2n + 1] \longleftrightarrow \tfrac{1}{2} e^{j\omega/2} \left(X(e^{j\omega/2}) - X(e^{j(\omega/2 - \pi)})\right)
$$

- **Example** [Derived]. For $x[n] = (0.5)^n u[n]$, the even samples are $(0.25)^n u[n]$ and the odd ones are $0.5 (0.25)^n u[n]$, so

$$
G(e^{j\omega}) = \frac{1}{1 - 0.25 e^{-j\omega}} \qquad H(e^{j\omega}) = \frac{0.5}{1 - 0.25 e^{-j\omega}} \qquad G(e^{j2\omega}) + e^{-j\omega} H(e^{j2\omega}) = \frac{1 + 0.5 e^{-j\omega}}{1 - 0.25 e^{-j2\omega}} = \frac{1}{1 - 0.5 e^{-j\omega}}
$$

- **Upsampling** [Text 4.6, Derived]. Inserting $L - 1$ zeros gives $X(e^{j\omega L})$, a compressed spectrum that repeats every $2\pi/L$. A delay of 1 before upsampling is a delay of L after.

### 5.3 (−1)^n and downsampling by 2

[Derived; the wavelet rows in L23 rely on it]

- $x[n]$ and $(-1)^n x[n]$ have the same even samples, so downsampling by 2 cannot tell a band from its copy shifted by π.
- A highpass band comes out reversed. Downsampling by 2 sends ω in $[\pi/2, \pi]$ to $2(\pi - \omega)$ in $[0, \pi]$: for example $\cos(0.9\pi n)$ becomes $\cos(0.2\pi n)$.

### 5.4 Sampling a continuous-time signal, and compressed sampling

[L15, L24]

- Sampling every T repeats the spectrum every $2\pi/T$; aliasing is overlap between those shifted copies.
- A uniform mask that keeps every L-th sample has a comb spectrum, so every true peak is copied at full height, shifted by multiples of $N/L$ bins: coherent aliasing. A random mask spreads the copies into low-level grass instead [L24].

---

## 6. Shifts in the TDFT

### 6.1 The window looks ahead

[Sheet, L19, PS10 P1]

$$
X_w[n, \omega) = \sum_{m=-\infty}^{\infty} w[m] x[n + m] e^{-j\omega m}
$$

- Column n is the DTFT of $w[m] x[n + m]$: the signal advanced by n under a fixed window. PS10 P1 writes it as the DTFT of $g[m] = w[m] x[n_0 + m]$.
- Column n sees $x[n], \ldots, x[n + N_w - 1]$. So an event at time $n_0$ shows up in columns $n_0 - N_w + 1$ through $n_0$ [Derived]. For $x[n] = \delta[n - 5]$ and a 4-point rectangle, $X_w[n, \omega) = e^{-j\omega(5 - n)}$ for $2 \le n \le 5$ and 0 otherwise.

### 6.2 Shift properties

[L19; the frequency shift is Derived]

$$
x[n - n_0] \longrightarrow X_w[n - n_0, \omega) \qquad e^{j\omega_0 n} x[n] \longrightarrow e^{j\omega_0 n} X_w[n, \omega - \omega_0)
$$

- There is no phase factor in the time shift, because the window slides along with the signal. Compare the DTFT's $e^{-j\omega n_0}$.
- In the discrete TDFT, $X_w[n, k] = X_w[nL, 2\pi k/M)$, a delay of qL moves the columns by q. A delay that is not a multiple of L is not a column shift [Derived].
- A windowed exponential [L19; integrals note]: $x[n] = e^{j\omega_0 n}$ gives $X_w[n, \omega) = e^{j\omega_0 n} W(e^{j(\omega - \omega_0)})$, the window's spectrum shifted to $\omega_0$.

### 6.3 Each row is a frequency-shifted filter

[Sheet, L19, L23, PS10 P2, PS10 P3, PS10 P4]

$$
X_w[n, \omega_0) = x[n] \ast w[-n] e^{j\omega_0 n} \qquad w[-n] e^{j\omega_0 n} \longleftrightarrow W(e^{j(\omega_0 - \omega)})
$$

- Flip, then modulate: $w[-n] \longleftrightarrow W(e^{-j\omega})$, and the shift by $\omega_0$ gives $W(e^{-j(\omega - \omega_0)})$, the window's response moved to center $\omega_0$. Its magnitude has the same shape for every row [PS10 P3].
- PS10 P3: a 4-point rectangle at $\omega_0 = \pi/2$ peaks at 4 at $\pi/2$ and has nulls at 0, π and $-\pi/2$.
- PS10 P2: at $\omega_0 = 0$ with $w[n] = n\left(u[n] - u[n-4]\right)$, the filter is $q[n] = w[-n] = 3\delta[n+3] + 2\delta[n+2] + \delta[n+1]$, which is noncausal.
- Lowpass form [L19, PS10 P4]: shift down with $e^{-j\omega_0 n}$, filter with $w[-n]$, whose response is $W(e^{-j\omega})$, then shift back up with $e^{j\omega_0 n}$.
- Discrete TDFT [L23]: row k is the bandpass filter $H_k(e^{j\omega}) = W(e^{-j(\omega - 2\pi k/M)})$, centered at $2\pi k/M$, followed by downsampling by L.

### 6.4 Shifted windows in reconstruction

[L19, Text 10.3; the FBS sum is Derived]

- **Filter-bank summation.** Adding the M rows gives copies of x shifted by multiples of M:

$$
\sum_{k=0}^{M-1} X_w[n, 2\pi k/M) = M \sum_{r} w[rM] x[n + rM]
$$

  The copies vanish only if $w[rM] = 0$ for $r \ne 0$, which leaves $M w[0] x[n]$. That is the FBS condition, and any window no longer than M meets it.
- **Overlap-add.** If $\sum_r w[n - rR] = C$ for all n, then $x[n] = \frac{1}{C} \sum_r x_r[n - rR]$: each windowed segment $x_r[m] = x[rR + m] w[m]$ is shifted back to where it came from. For example, $[0.5, 1, 0.5]$ with $R = 2$ sums to 1.
- **GFBS.** The synthesis window is shifted by multiples of L: $\sum_i f[n - iL] w[n - iL - pM] = \delta[p]$ for all n.

---

## 7. Shifts in the cepstrum, PSM, 2-D signals and the DCT

### 7.1 Cepstrum

[L20, PS11 P2, PS11 P3]

A delay multiplies the spectrum by $e^{-j\omega n_0}$, so it adds $-j\omega n_0$ to the complex log. The inverse DTFT of that term spreads over all n instead of moving anything:

$$
\delta[n - n_0] \longrightarrow \hat{x}[n] = -n_0 \frac{(-1)^n}{n} \text{ for } n \ne 0 \qquad \hat{x}[0] = 0
$$

- So the cepstrum of $x[n - n_0]$ is $\hat{x}[n] - n_0 (-1)^n / n$ for $n \ne 0$, not $\hat{x}[n - n_0]$. The extra term is nonzero for $n \lt 0$, so a delayed minimum-phase signal no longer has a causal cepstrum, and the lifters $u[n]$ and $u[-n]$ no longer separate the parts. Remove the linear phase before taking the cepstrum.
- **Shift ambiguity** [L20 slide 9]. $x[n-1] \ast h[n+1] = x[n] \ast h[n]$, so blind deconvolution cannot decide which of x and h carries a delay.
- **Echoes** [Text 13.9]. $\delta[n] + \alpha\delta[n - N_0]$ with $\vert\alpha\vert \lt 1$ has its cepstrum at multiples of the echo delay, $\sum_{k \ge 1} (-1)^{k+1} \frac{\alpha^k}{k} \delta[n - kN_0]$, which is how a cepstrum finds an echo.

### 7.2 PSM

[Sheet, L21]

- $r[m] = \sum_n x[n] x[n - m]$ compares the data with a shifted copy of itself, and $r[-m] = r[m]$.
- The normal-equation matrix has entries $r[\vert i - j \vert]$ that depend only on the shift between row and column, which is why it is Toeplitz.
- The error $e[n] = x[n] + \sum_{k=1}^{P} a_k x[n-k]$ predicts each sample from shifted past samples.
- Delaying the data leaves every $r[m]$, and so the model, unchanged [Derived].

### 7.3 2-D signals

[Sheet, L22; modulation and the 2-D DFT are Derived]

$$
x[n_1 - m_1, n_2 - m_2] \longleftrightarrow e^{-j\omega_1 m_1} e^{-j\omega_2 m_2} X(e^{j\omega_1}, e^{j\omega_2})
$$

$$
e^{j(\theta_1 n_1 + \theta_2 n_2)} x[n_1, n_2] \longleftrightarrow X(e^{j(\omega_1 - \theta_1)}, e^{j(\omega_2 - \theta_2)})
$$

$$
x[\langle n_1 - m_1 \rangle_{N_1}, \langle n_2 - m_2 \rangle_{N_2}] \longleftrightarrow W_{N_1}^{k_1 m_1} W_{N_2}^{k_2 m_2} X[k_1, k_2]
$$

- Lecture 22 calls the 2-D systems linear shift-invariant (LSI). A 2-D signal is a sum of shifted 2-D impulses, and the output is a sum of shifted copies of $h[n_1, n_2]$.
- Shifts add along each axis under 2-D convolution, so an $N_1 \times N_2$ signal convolved with an $M_1 \times M_2$ filter is $(N_1 + M_1 - 1) \times (N_2 + M_2 - 1)$.

### 7.4 DCT

[L22]

$$
C^{2}(\omega) = e^{-j\omega/2} \mathrm{DTFT} \lbrace x[n] + x[-n-1] \rbrace \qquad C^{2}[k] = C^{2}(e^{j2\pi k/(2M)}) \qquad C^{2}[k] = 2\mathrm{Re} \lbrace X[k] e^{-j\pi k/(2M)} \rbrace
$$

- $x[n] + x[-n-1]$ is symmetric about $n = -\tfrac{1}{2}$. The factor $e^{-j\omega/2}$ is a half-sample delay that moves the center of symmetry to 0, so $C^{2}(\omega) = 2\sum_{n=0}^{M-1} x[n] \cos\left(\omega (n + \tfrac{1}{2})\right)$ is real [Derived].
- In the fast form, $X[k]$ is the 2M-point DFT of x padded with zeros, and $e^{-j\pi k/(2M)}$ is the same half-sample shift evaluated at $\omega = \pi k/M$.
- DCT-1 needs no shift: $x_{\alpha}[n] + x_{\alpha}[-n]$ is already symmetric about 0, so $C^{1}[k]$ samples its DTFT at $2\pi k/(2M - 2)$ [L22].
- The DCT has no simple shift theorem; a circular shift of x changes the values of $\vert C^{2}[k] \vert$ [Derived].
- Example [Derived]: for $M = 2$ and $x = [a, b]$, $C^{2}[0] = 2(a + b)$ and $C^{2}[1] = \sqrt{2}(a - b)$.

---

## 8. Shifts in filter design

[L7, L8, L12, L13, FIR deck, PS02 2.37, PS05 5.25a, PS05 5.58, PS06 5.19, MT1 1C, MT2 3B]

- **Linear phase is a delayed zero-phase filter.** For Type I, $H(e^{j\omega}) = R(\omega) e^{-jL\omega}$ with $R(\omega)$ real; the delay $L = M/2$ is what makes the symmetric filter causal [L12, L13, FIR deck].
- **Group delay is the center of symmetry.** Support $n_1 \le n \le n_2$ gives $\tau_g = (n_1 + n_2)/2$, and delaying h by d adds d [PS06 5.19]. MT1 1C: $\tau_g = 2.5$ needs a length of 6, for example six taps of $\tfrac{1}{6}$ on $0 \le n \le 5$.
- **Ideal filters with delay** are sincs centered at $n_d$ (Section 2.1) [Sheet, PS02 2.37].
- **Highpass from lowpass, two ways** [PS05 5.25a, Derived]. $(-1)^n h_{lp}[n]$ moves the cutoff $\omega_c$ to $\pi - \omega_c$, while $\delta[n] - h_{lp}[n]$ keeps it at $\omega_c$. With $\omega_c = \pi/4$ the first passes $3\pi/4 \le \vert\omega\vert \le \pi$ and the second passes $\pi/4 \lt \vert\omega\vert \le \pi$.
- **Modulation and the four types** [MT2 3B, PS05 5.58]. With M even, $(-1)^n$ keeps Type I as Type I and Type III as Type III; with M odd, Types II and IV swap. See the Filters note, Section 6.3, and its trap 8 on PS05 5.58.
- **Bandpass from lowpass** [Derived]. $2\cos(\omega_0 n) h_{lp}[n]$ puts copies of the lowpass at $\pm\omega_0$. A lowpass with cutoff π/4 and $\omega_0 = \pi/2$ gives a real bandpass on $\pi/4 \le \vert\omega\vert \le 3\pi/4$ with gain 1. Using $e^{j\omega_0 n}$ alone rotates every pole and zero by $\omega_0$ and gives a complex filter.

---

## 9. If you see this, do that

| You see | It means | Section |
|---|---|---|
| $x[n_0 - n]$ | flip, then delay by $n_0$ | 1.1 |
| $x[Mn + r]$ | advance by r, then downsample by M | 5.2 |
| $e^{-j\omega n_0}$ times a spectrum | a delay by $n_0$ | 2.1 |
| $X(e^{j(\omega - \omega_0)})$ | multiplication by $e^{j\omega_0 n}$ | 2.2 |
| $H(e^{j(\omega - \pi)})$ or $H(-z)$ | $(-1)^n h[n]$ | 2.2, 3.3 |
| a constant phase β on top of a linear phase | $\tau_p \ne \tau_g$; the carrier and envelope shift differently | 2.4 |
| $z^{-n_0} X(z^{-1})$ | $x[-n + n_0]$ | 3.2 |
| $X(z/z_0)$ | $z_0^n x[n]$ | 3.3 |
| $e^{-j2\pi km/N} X[k]$ | rotate right by m | 4.2 |
| $e^{j2\pi km/N} X[k]$ | rotate left by m | 4.2 |
| $X[\langle k - k_0 \rangle_N]$ | multiplication by $e^{j2\pi k_0 n/N}$ | 4.2 |
| $X[\langle -k \rangle_N]$ | circular flip, with $x[0]$ fixed | 4.2 |
| $\sum_r x[n + rN]$ | sampling the DTFT at N points | 4.4 |
| $W_N^k$ in an FFT | the one-sample delay of the odd samples | 4.5 |
| $X_w[n - n_0, \omega)$ | the input delayed by $n_0$ | 6.2 |
| $W(e^{j(\omega_0 - \omega)})$ | the TDFT row filter $w[-n] e^{j\omega_0 n}$ | 6.3 |
| $-n_0 (-1)^n / n$ in a cepstrum | a delay of $n_0$ in the signal | 7.1 |
| $e^{-j\omega/2}$ | a half-sample delay: the DCT-2, or an even-length linear-phase filter | 7.4, 8 |

---

## 10. Practice problems with answers

Each answer was checked numerically.

1. **Reading shifts.** For $x[n] = \delta[n] + 2\delta[n-1] + 3\delta[n-2] + 4\delta[n-3]$, sketch $x[2 - n]$, $x[2n - 1]$, $x[2n - 2]$ and $x[3 - 2n]$.
   - $x[2 - n]$: 4, 3, 2, 1 at $n = -1, 0, 1, 2$.
   - $x[2n - 1]$: 2 at $n = 1$ and 4 at $n = 2$, the odd samples.
   - $x[2n - 2]$: 1 at $n = 1$ and 3 at $n = 2$, which is $x[2n] = [1, 3]$ delayed by 1.
   - $x[3 - 2n]$: 4 at $n = 0$ and 2 at $n = 1$.
2. **Order of shift and modulation.** For the same x, find the DTFTs of $y[n] = e^{j\pi n/2} x[n - 3]$ and $v[n] = e^{j\pi(n-3)/2} x[n - 3]$, and evaluate both at $\omega = \pi/2$.
   - $Y(e^{j\omega}) = e^{-j3(\omega - \pi/2)} X(e^{j(\omega - \pi/2)}) = -j e^{-j3\omega} X(e^{j(\omega - \pi/2)})$, so $Y(e^{j\pi/2}) = X(e^{j0}) = 10$.
   - $V(e^{j\omega}) = e^{-j3\omega} X(e^{j(\omega - \pi/2)})$, so $V(e^{j\pi/2}) = e^{-j3\pi/2} \cdot 10 = 10j$.
3. **Flip, shift and ROC.** For $x[n] = (0.5)^n u[n]$ and $y[n] = x[-n + 2]$, find $Y(z)$, its poles and its ROC.
   - $Y(z) = z^{-2} X(z^{-1}) = \frac{z^{-2}}{1 - 0.5z}$. Two poles at $z = 0$, because $y[n]$ ends at $n = 2$, and one at $z = 2$. The ROC is $0 \lt \vert z \vert \lt 2$, and $y[n]$ is left-sided.
4. **Circular moves.** For the 4-point signal $x = [a, b, c, d]$, find the signals whose DFTs are $e^{j2\pi k/4} X[k]$, $(-1)^k X[k]$, $X[\langle -k \rangle_4]$ and $X[\langle k - 1 \rangle_4]$, and the DFT of $[d, c, b, a]$.
   - $[b, c, d, a]$; $[c, d, a, b]$; $[a, d, c, b]$; $[a, jb, -c, -jd]$.
   - $[d, c, b, a]$ is $x[3 - n]$, so its DFT is $e^{j2\pi k/4} X[\langle -k \rangle_4] = j^k X[\langle -k \rangle_4]$.
5. **Odd samples.** For $x[n] = (0.5)^n u[n]$, find the DTFTs of $x[2n]$ and $x[2n + 1]$ and check Lecture 17's recombination.
   - $\frac{1}{1 - 0.25 e^{-j\omega}}$ and $\frac{0.5}{1 - 0.25 e^{-j\omega}}$; the recombination returns $\frac{1}{1 - 0.5 e^{-j\omega}}$ (Section 5.2).
6. **TDFT columns.** With a 4-point rectangular window, which columns of $X_w[n, \omega)$ are nonzero for $x[n] = \delta[n - 5]$, and what changes for $\delta[n - 8]$?
   - Columns 2 to 5, with $X_w[n, \omega) = e^{-j\omega(5 - n)}$. For $\delta[n - 8]$, columns 5 to 8 hold the same values: the whole picture moves right by 3.
7. **Cepstrum of a delayed signal.** $x[n] = \delta[n] - \tfrac{1}{2}\delta[n-1]$ has $\hat{x}[n] = -\frac{(1/2)^n}{n} u[n-1]$ [L20]. Find the cepstrum of $y[n] = x[n - 2]$. Is it causal?
   - $\hat{y}[n] = \hat{x}[n] - 2(-1)^n/n$ for $n \ne 0$, and $\hat{y}[0] = 0$. For example $\hat{y}[1] = 1.5$ and $\hat{y}[-1] = -2$. It is not causal, although the only finite zero of $Y(z)$ is inside the unit circle: the delay spoiled it.
8. **2-D.** Find the 2-D DTFT of $\delta[n_1 - 1, n_2 + 2]$, and the size of a $3 \times 2$ signal convolved with a $2 \times 4$ filter.
   - $e^{-j\omega_1} e^{j2\omega_2}$; $4 \times 5$.
9. **DCT-2.** Find the DCT-2 of $x = [3, 1]$, directly and through the 4-point DFT.
   - Directly, $C^{2} = [8, 2\sqrt{2}]$. The 4-point DFT of $[3, 1, 0, 0]$ has $X[0] = 4$ and $X[1] = 3 - j$, and $2\mathrm{Re} \lbrace (3 - j) e^{-j\pi/4} \rbrace = 2\sqrt{2}$.
10. **Delay, then shift by π.** Find $y[n] = (-1)^n x[n - 2]$ for $x[n] = \cos(\pi n/4)$.
    - The delay makes $\cos(\pi n/4 - \pi/2)$, and $(-1)^n$ moves the frequency to $\pi - \pi/4 = 3\pi/4$ and flips the sign of the phase: $y[n] = \cos(3\pi n/4 + \pi/2) = -\sin(3\pi n/4)$.

---

## 11. Traps

1. **Order of operations.** $x[n_0 - n]$ is flip, then delay. Delaying first and then flipping gives $x[-n - n_0]$ [PS01 2.21b].
2. **Directions.** $e^{-j\omega n_0}$ and $W_N^{km} = e^{-j2\pi km/N}$, with their minus signs, are delays and right rotations. $e^{j\omega_0 n}$ moves the spectrum toward $+\omega_0$. In MT2 2D, $[4, 1, 2, 3]$ is right; $[2, 3, 4, 1]$ would be the advance.
3. **Convolution adds shifts, multiplication doesn't** [L1]. $x[n - n_0] \ast h[n - n_0] = y[n - 2n_0]$, but $x[n - n_0] h[n - n_0] = g[n - n_0]$.
4. **Modulate-then-delay is not delay-then-modulate.** They differ by the constant $e^{j\omega_0 n_0}$ (Section 2.3, practice problem 2).
5. **PS03 3.40's ROC.** The official solution gives $\vert z \vert \gt 0.5$ for $Y(z) = \frac{4z}{1 - 0.5z^{-1}}$ and for $H(z)$. But $y[-1] = 4$ and $h[-1] = 4$, so both have a pole at $z = \infty$ and both ROCs are $0.5 \lt \vert z \vert \lt \infty$. Its conclusions, stable and not causal, still hold; the sheet's shift property says nothing about the ROC, so this is easy to miss.
6. **PS03 3.37's poles at the origin.** The official solution says $Y(z)$ has three poles at $z = 0$, adding the three from $z^{-3}$. But they first cancel zeros: X(z), with one zero at 0 and three poles, has two zeros at ∞, which $X(z^{-1})$ moves to the origin, so $3 - 2 = 1$ pole remains. In the time domain, $X(z) = A z^{-2} / \left((1 + \tfrac{3}{4} z^{-1})(1 - p z^{-1})(1 - p^{\ast} z^{-1})\right)$ with $p = \tfrac{1}{2} + \tfrac{1}{2}j$ means x[n] starts at $n = 2$, so $y[n] = x[3 - n]$ ends at $n = 1$: one pole. Three poles would need $x[0] \ne 0$, which means a triple zero of X(z) at the origin. The other poles, $-4/3$ and $1 \pm j$, and the ROC $0 \lt \vert z \vert \lt 4/3$ are right.
7. **Circular versus linear.** In an N-point DFT problem, every shift and flip is mod N. $x[-n]$ and $x[n - m]$ generally aren't N-point signals [L15].
8. **Downsampling and shifts don't commute.** Only delays that are multiples of M pass through a downsampler by M as shifts (Section 5.2).
9. **The TDFT looks ahead and has no shift phase.** Column n uses $x[n]$ to $x[n + N_w - 1]$, a delayed input just moves the columns, and in the discrete TDFT only delays that are multiples of L do that (Section 6).
10. **A delay is not a cepstral shift.** It adds $-n_0 (-1)^n / n$ everywhere and makes the cepstrum two-sided (Section 7.1).
11. **Two highpass filters.** $(-1)^n h_{lp}[n]$ and $\delta[n] - h_{lp}[n]$ have different cutoffs, $\pi - \omega_c$ and $\omega_c$ (Section 8).
12. **Fractional delays are ideal.** $e^{-j\omega t_0}$ with a non-integer $t_0$ needs an infinitely long, noncausal sinc [L6].
13. **A constant phase is not a delay.** With $\beta \ne 0$, the phase delay varies with frequency even though the group delay is constant [L7].
14. **Reduce frequencies and bins.** $e^{j(\omega_0 + 2\pi)n} = e^{j\omega_0 n}$, so a shift by $\omega_0 + 2\pi$ is the same shift; in the DFT, $k_0$ and m are taken mod N [PS08 8.6c].

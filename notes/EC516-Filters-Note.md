# EC 516 Final: Filters

A companion to `EC516-Final-Study-Note.md` and `EC516-Integrals-and-Derivatives.md`. It gathers everything about filters that the final can ask, sorted by the kind of question. It is built from the Lecture 4–13 notes, the two Lecture 14 decks, Lectures 16, 19, 23 and 25, the PS01–PS11 solutions, the Midterm 1 and Midterm 2 solutions, and the final formula sheet.

Filters are most of the exam: 16 of the 20 midterm parts were filter questions, namely every part of Midterm 1 and parts 1A–1D, 2B and 3B of Midterm 2.

**Tags**, as in the main note:

- MT1 or MT2: used in a midterm solution.
- L: shown in that lecture. "FIR deck" and "IIR deck" are the two Lecture 14 slide sets.
- PS: used in a homework solution.
- Sheet: printed on the final formula sheet.
- Text: textbook only (Oppenheim and Schafer, 3rd edition). Lowest priority.
- Derived: not written anywhere in the course, but one or two lines from something that is. Every Derived example was checked numerically.

**Standing assumptions.** Filters are causal unless a problem says otherwise: $h[n] = 0$ for $n \lt 0$ [L4]. Frequencies are in radians per sample. N is the length of an FIR impulse response and $M = N - 1$ is its order, as on the sheet; a Type I filter has $L = M/2$.

**Contents**

0. Where filters show up on the final
1. Definitions
2. Filter outputs
3. Difference equations and cost
4. Poles, zeros, ROC and the shape of the magnitude
5. Phase delay and group delay
6. Generalized linear phase: Types I–IV
7. All-pass and minimum-phase filters
8. Specifications, and FIR or IIR
9. Optimal (minimax) FIR design
10. IIR design: bilinear transformation and Butterworth
11. Filtering and plotting with the DFT
12. Filters around downsampling
13. Filters inside the Problem 3 topics
14. If you see this, do that
15. Practice problems with answers
16. Traps

## The short version

1. Causal is assumed. An FIR filter has all its poles at $z = 0$, so it is always stable. A causal IIR filter is stable exactly when every pole is strictly inside the unit circle [L3, L4].
2. Input $e^{j\omega_0 n}$ gives $H(e^{j\omega_0}) e^{j\omega_0 n}$. Reduce $\omega_0$ to $(-\pi, \pi]$ first, and check that the unit circle is in the ROC [L6, MT1 2A, MT2 1C].
3. Count multiplications per output as the stored coefficients other than 0 and ±1. A geometric FIR filter, $h[n] = a^n$ for $0 \le n \le N-1$, needs only 2: $y[n] = a y[n-1] + x[n] - a^N x[n-N]$ [L4, MT2 1B].
4. Zeros make valleys, exact nulls if they sit on the unit circle. Poles make peaks. The closer to the circle, the sharper; poles and zeros at the origin change nothing [L9].
5. $\tau_g = -\frac{d}{d\omega} \arg H(e^{j\omega})$. A symmetric or antisymmetric FIR filter has constant group delay equal to its center of symmetry, $M/2$ [L7, L8, MT1 1C, PS06 5.19].
6. Forced zeros: Type II at $z = -1$, Type III at $z = \pm 1$, Type IV at $z = 1$. Multiplying by $(-1)^n$ swaps lowpass and highpass and, for odd M, swaps Types II and IV [MT2 3B, PS05 5.37].
7. Causal IIR filters cannot have generalized linear phase. If you need constant group delay, use FIR; if phase doesn't matter, IIR is cheaper [L10, L11].
8. All-pass: $\frac{z^{-1} - a^{\ast}}{1 - a z^{-1}}$, with its pole at a and its zero at $1/a^{\ast}$. For real coefficients, pair it with its conjugate [L10, L11].
9. Minimax Type I: $R(\omega) = P(\cos\omega)$ with P of order L. The optimum has at least $L + 2$ and at most $L + 3$ alternations [Sheet, L13, MT2 2B].
10. Bilinear transformation: $\Omega = \tan(\omega/2)$. The Butterworth order comes from the two band-edge equations, rounded up, and the digital filter has N zeros at $z = -1$ [Sheet, IIR deck].
11. DFT filtering gives the linear convolution only if $N \ge L_x + L_h - 1$; otherwise the tail wraps around [L16, PS09 8.30].
12. A TDFT row is $x[n]$ through the bandpass filter $w[-n] e^{j\omega_0 n}$, whose frequency response is $W(e^{j(\omega_0 - \omega)})$ [Sheet, PS10 P2, PS10 P3].

---

## 0. Where filters show up on the final

The final is Wednesday, December 16, 9:00 am, in CDS 262: one hour, ten 10-point parts [L25].

| Exam problem | Filter topics | Midterm evidence | Sections |
|---|---|---|---|
| 1: Midterm 1 material, Lectures 1–9, 40 points | outputs for given inputs, difference equations and their cost, pole-zero plots and ROCs, group delay, linear phase, pole-zero geometry | all ten MT1 parts; MT2 1A–1D | 1–6 |
| 2: Midterm 2 material, Lectures 10–18, 40 points | all-pass filters, real coefficients, specifications, minimax FIR design, Butterworth through the bilinear transformation, types under modulation, filtering with the DFT | MT2 2B, MT2 3B | 6–12 |
| 3: contextual, Lectures 19–25, 20 points | TDFT rows as bandpass filters, constant-Q banks and wavelets, minimum and maximum phase in the cepstrum, the all-pole PSM filter, 2-D filters, why LTI filters fail on clicks | PS10, PS11 | 13 |

Midterm 2's Problem 1 reused Midterm 1 material, which is why MT2 1A–1D sit in the first row. Taught but not yet tested, so worth extra practice: all-pass design, Butterworth design through the bilinear transformation, and filtering with the DFT when the tail wraps around.

**What the sheet already gives you about filters** [Sheet; main note, Section 0]

- The convolution sum, the DTFT pair, the ideal lowpass sinc pair, the z-transform, and $a^n u[n] \longleftrightarrow 1/(1 - a z^{-1})$.
- The recursive and non-recursive difference equations.
- The FIR and IIR definitions, both causal. An FIR filter has a rational z-transform and $h[n] = 0$ outside $0 \le n \le N-1$. An IIR filter has a rational $H(z)$ with at least one pole away from the origin.
- Types I–IV by length and symmetry only.
- The bilinear transformation $H_d(z) = H_a\left(\frac{1 - z^{-1}}{1 + z^{-1}}\right)$.
- The alternation theorem and the Chebyshev recursion.
- Downsampling by M, the DFT and, on page 3, the TDFT with its filter form, the PSM model and 2-D convolution.

Everything else in this note you have to remember.

---

## 1. Definitions

- **Filter** [L4]. An LTI system, $y[n] = \sum_k h[k] x[n-k] = h[n] \ast x[n]$, with frequency response $H(e^{j\omega})$ and system function $H(z)$. What a filter does is convolution.
- **Practical** [L4]. The convolution takes a finite number of multiplications and additions per output sample.
- **Causal** [L4]. $h[n] = 0$ for $n \lt 0$. The course assumes this throughout because it simplifies the analysis, and then $y[n] = \sum_{k=0}^{\infty} h[k] x[n-k]$.
- **FIR** [Sheet, L4]. Length N. All its poles are at the origin, so its ROC is $\vert z \vert \gt 0$, it is stable, and its frequency response always exists.
- **IIR** [Sheet, L4, L5]. Causal and rational, with at least one pole away from the origin, so $h[n]$ never ends. Its ROC is outside the outermost pole, so it is stable exactly when every pole is strictly inside the unit circle [L3, PS03 3.21]. With distinct poles $d_k$, $h[n]$ is a combination of the terms $d_k^n u[n]$, plus impulses when the numerator's degree is at least the denominator's [L5, PS03 3.21d].
- **Stable** [L3]. $\sum_n \vert h[n] \vert \lt \infty$, which is the same as the ROC containing $\vert z \vert = 1$. Only then is $H(e^{j\omega})$ the value of $H(z)$ on the unit circle.
- **Real** [L11]. These four statements are equivalent: $h[n]$ is real; $H(z) = H^{\ast}(z^{\ast})$; poles and zeros come in conjugate pairs; the stored coefficients of the difference equation are real. A real filter has an even magnitude and an odd phase, so a specification needs only $0 \le \omega \le \pi$ [L5].

---

## 2. Filter outputs

These are the cheapest points on the exam. Midterm 1 had five of them.

### 2.1 Exponentials and sinusoids

[L1, L6, MT1 2A, MT2 1C, PS02 2.41, PS03 3.30c]

$$
x[n] = z_0^n \Longrightarrow y[n] = H(z_0) z_0^n \qquad x[n] = e^{j\omega_0 n} \Longrightarrow y[n] = H(e^{j\omega_0}) e^{j\omega_0 n}
$$

For real $h[n]$:

$$
A\cos(\omega_0 n + \phi) \longrightarrow A \left\vert H(e^{j\omega_0}) \right\vert \cos\left(\omega_0 n + \phi + \arg H(e^{j\omega_0})\right)
$$

**Recipe**

1. Reduce $\omega_0$ to $(-\pi, \pi]$: $3\pi/2$ becomes $-\pi/2$, and $15\pi/4$ becomes $-\pi/4$ [PS02 2.41, PS01 2.62]. Then use $\cos(-\theta) = \cos\theta$ to make the frequency positive, which flips the sign of the input phase.
2. Check that $z_0$, or the unit circle, is in the ROC [MT2 1C].
3. Evaluate H at $\omega_0$. For $(-1)^n$ that is $H(-1)$, and for a constant input it is $H(1)$.
4. If $h[n]$ is complex, split the cosine into $e^{j\omega_0 n}$ and $e^{-j\omega_0 n}$ and evaluate H at $+\omega_0$ and at $-\omega_0$ separately [PS01 2.62].

**Worked cases**

| Filter | Input | Output | Source |
|---|---|---|---|
| $y[n] = x[n] - x[n-1]$ | $(-1)^n$ | $H(-1) = 2$, so $2(-1)^n$ | MT1 2A |
| $\frac{1 - z^{-1}}{1 - 0.25z^{-2}}$ | $\cos(0.5\pi n)$ | $H(e^{j0.5\pi}) = \frac{1 + j}{1.25} = 0.8\sqrt{2} e^{j\pi/4}$, so $0.8\sqrt{2} \cos(0.5\pi n + \pi/4)$ | PS03 3.30c |
| unit magnitude, phase $-\omega/3 - \pi/2$ for $0 \lt \omega \le \pi$ | $\cos(3\pi n/2 + \pi/4) = \cos(\pi n/2 - \pi/4)$ | the phase at $\pi/2$ is $-2\pi/3$, so $\cos(\pi n/2 - 11\pi/12)$ | PS02 2.41 |
| $e^{-j(\omega/2 + \pi/4)}$ on $(-\pi, \pi]$, complex h | $\cos(15\pi n/4 - \pi/3) = \cos(\pi n/4 + \pi/3)$ | $e^{-j\pi/4} \cos(\pi n/4 + 5\pi/24)$ | PS01 2.62 |
| $\frac{1 - 2z^{-1}}{1 + 2z^{-1} + 3z^{-2}}$ | $(-1)^n$ | $H(-1) = 3/2$, so $1.5(-1)^n$, but only for the stable anticausal ROC; see Section 16 | MT2 1C |

### 2.2 Steps, impulses and inputs given by a z-transform

- **Step** [PS01 2.29, MT1 2B]. The output is the running sum $s[n] = \sum_{k=-\infty}^{n} h[k]$. Through the first difference, $u[n] - u[n-1] = \delta[n]$.
- **Input given by X(z)** [MT1 2C]. Multiply, cancel, then invert: $(1 - z^{-1}) \cdot \frac{1}{1 - z^{-2}} = \frac{1}{1 + z^{-1}}$, so $y[n] = (-1)^n u[n]$. The ROC of $Y(z)$ contains the overlap of the two ROCs, and grows when a pole cancels.
- **Mixed inputs** [PS02 2.45]. Split by linearity. Sinusoids go through $H(e^{j\omega})$; impulses and steps go through convolution, so each $\delta[n - k]$ becomes $h[n - k]$.
- **Input for a desired output** [PS03 3.30b]. $X(z) = Y(z)/H(z)$. For $H(z) = \frac{1 - z^{-1}}{1 - 0.25z^{-2}}$ and $y[n] = \delta[n] - \delta[n-1]$, this gives $x[n] = \delta[n] - 0.25\delta[n-2]$.

### 2.3 Ideal filters

[Sheet, PS02 2.37, PS02 2.45]

$$
G \frac{\sin\left(\omega_c (n - n_d)\right)}{\pi (n - n_d)} \longleftrightarrow G e^{-j\omega n_d} \text{ for } \vert\omega\vert \lt \omega_c \text{ and } 0 \text{ for } \omega_c \lt \vert\omega\vert \le \pi
$$

$$
h_{hp}[n] = \delta[n] - \frac{\sin(\omega_c n)}{\pi n} \qquad h_{bp}[n] = \frac{\sin(\omega_b n) - \sin(\omega_a n)}{\pi n} \qquad h_{lp}[0] = \frac{\omega_c}{\pi}
$$

- **Cascades multiply bands** [PS02 2.37]. $H_1 = e^{-j\omega}$ on $0.25\pi \lt \vert\omega\vert \le \pi$ times $H_2 = 2$ on $\vert\omega\vert \le 0.5\pi$ leaves $2e^{-j\omega}$ on $0.25\pi \lt \vert\omega\vert \le 0.5\pi$. So $h[n] = \frac{2\sin\left(0.5\pi(n-1)\right) - 2\sin\left(0.25\pi(n-1)\right)}{\pi(n-1)}$, with $h[1] = 0.5$.
- A sinusoid in the passband comes out scaled by the gain, and one in the stopband disappears [PS02 2.45].
- Ideal filters are not practical. A flat band needs infinitely many poles and zeros, so there is no bound on the multiplications per output [L9].
- **Trap** [MT1 2D]. A sinc whose cutoff is above π is not an ideal lowpass: $\frac{\sin(4.5\pi n)}{\pi n} = \frac{\sin(0.5\pi n)}{\pi n} + 4\delta[n]$, a gain of 5 below $0.5\pi$ and 4 above it. The official answer of 0 is wrong; see the main note, Section 6.

### 2.4 Zeros that remove inputs

[MT1 1D, MT1 3]

A zero at $e^{j\omega_0}$ makes $H(e^{j\omega_0}) = 0$, which removes $e^{j\omega_0 n}$ completely. For real $h[n]$ the conjugate zero comes with it, so the whole cosine at $\omega_0$ is removed.

- MT1 3: $h[n] = (-1)^n\left(u[n] - u[n-4]\right) = [1, -1, 1, -1]$ has $H(z) = \frac{1 - z^{-4}}{1 + z^{-1}}$, with zeros at 1, j and $-j$. It removes DC and $\omega = \pi/2$, so the input $1 + \cos(0.5\pi n + \phi)$ gives 0.
- MT1 1D: the 5-point moving sum has zeros at $e^{j2\pi k/5}$ for $k = 1, \ldots, 4$, so it removes those four frequencies.
- To build one yourself [Derived], multiply together $1 - z^{-1}$ for DC, $1 + z^{-1}$ for $\omega = \pi$, and $1 - 2\cos(\omega_0) z^{-1} + z^{-2}$ for $\pm\omega_0$. See practice problem 3.

---

## 3. Difference equations and cost

### 3.1 From a difference equation to H(z) and back

[Sheet, L5, MT1 1A, MT2 1A]

$$
y[n] = \sum_{k=1}^{N} a_k y[n-k] + \sum_{m=0}^{M} b_m x[n-m] \quad \Longleftrightarrow \quad H(z) = \frac{\sum_{m=0}^{M} b_m z^{-m}}{1 - \sum_{k=1}^{N} a_k z^{-k}}
$$

- Going back: write $H(z)$ as a ratio of polynomials in $z^{-1}$ with leading denominator coefficient 1, cross-multiply, and invert term by term [L4, L5, PS03 3.21c, PS05 5.28a].
- The textbook and the PSM model put the feedback terms on the left, so their denominator is $1 + \sum a_k z^{-k}$. Check which sign a problem uses before you trust a set of $a_k$ [main note, Section 6].
- Conjugate pairs expand as $\left(1 - re^{j\theta}z^{-1}\right)\left(1 - re^{-j\theta}z^{-1}\right) = 1 - 2r\cos(\theta) z^{-1} + r^2 z^{-2}$ [L5, PS05 5.28].

### 3.2 Impulse response, two ways

[L5, PS03 3.21d]

1. Directly: put $x[n] = \delta[n]$ and use $h[n] = 0$ for $n \lt 0$. With the sheet's form, $h[0] = b_0$ and $h[1] = a_1 b_0 + b_1$.
2. Partial fractions: $H(z) = \sum_r B_r z^{-r} + \sum_k \frac{A_k}{1 - d_k z^{-1}}$ with $A_k = \left(1 - d_k z^{-1}\right) H(z) \Big\vert_{z = d_k}$, so a causal filter has $h[n] = \sum_r B_r \delta[n - r] + \sum_k A_k d_k^n u[n]$. The polynomial part exists only if the numerator's degree is at least the denominator's. Repeated poles are not needed for EC516 exams [L5].

PS03 3.21d:

$$
\frac{4 + 0.25z^{-1} - 0.5z^{-2}}{(1 - 0.25z^{-1})(1 + 0.5z^{-1})} = 4 - \frac{1}{1 - 0.25z^{-1}} + \frac{1}{1 + 0.5z^{-1}} \quad \Longrightarrow \quad h[n] = 4\delta[n] - (0.25)^n u[n] + (-0.5)^n u[n]
$$

### 3.3 Counting multiplications

[L4, L5, MT1 1A, MT2 1A, MT2 1B]

- The sheet's recursive equation costs at most $N + M + 1$ multiplications per output. Coefficients equal to 0, 1 or −1 are free, so count only the others. Lecture 5's $y[n] = -\tfrac{1}{16} y[n-2] + x[n] - \tfrac{1}{2} x[n-1]$ costs 2.
- An N-point FIR filter in direct form costs at most N multiplications and $N - 1$ additions [L4].
- MT1 1A: the simplest IIR filter with exactly two multiplications is $y[n] = a y[n-1] + b x[n]$, so $h[n] = b a^n u[n]$. Choose a and b different from 0 and ±1, and $\vert a \vert \lt 1$ for stability.
- MT2 1A's $y[n] = 0.5y[n-1] + x[n] + x[n-1]$ costs one multiplication.

### 3.4 Recursive FIR filters

[L4, MT1 1B, MT2 1B]

$$
\sum_{n=0}^{N-1} a^n z^{-n} = \frac{1 - a^N z^{-N}}{1 - a z^{-1}} \quad \Longrightarrow \quad y[n] = a y[n-1] + x[n] - a^N x[n-N]
$$

| Impulse response | Recursive equation | Multiplications | Source |
|---|---|---|---|
| $(1/2)^n$ for $0 \le n \le 3$ | $y[n] = \tfrac{1}{2} y[n-1] + x[n] - \tfrac{1}{16} x[n-4]$ | 2 | L4 |
| 1 for $0 \le n \le 3$ | $y[n] = y[n-1] + x[n] - x[n-4]$ | 0 | MT1 1B |
| $(0.5)^n$ for $0 \le n \le 9$ | $y[n] = 0.5 y[n-1] + x[n] - (0.5)^{10} x[n-10]$ | 2 | MT2 1B |

- It works because the zero at $z = a$ cancels the pole, which assumes exact arithmetic [MT2 1B].
- Every FIR filter has infinitely many recursive equations: multiply $H(z)$ by a fake pole-zero pair $\frac{1 - \alpha z^{-1}}{1 - \alpha z^{-1}}$ and cross-multiply [L4].

---

## 4. Poles, zeros, ROC and the shape of the magnitude

### 4.1 Bookkeeping

[L3, L5, MT1 1D, MT2 1A, PS04 3.44c, PS05 5.28]

- Cancel common factors, then rewrite in positive powers of z to see the poles and zeros at the origin. Counting those at 0 and ∞, there are as many poles as zeros.
- Causal: the ROC is outside the outermost pole. FIR: $\vert z \vert \gt 0$. Stable: the ROC contains the unit circle.

| System | Zeros | Poles | ROC | Source |
|---|---|---|---|---|
| $1 + z^{-1} + z^{-2} + z^{-3} + z^{-4}$ | $e^{j2\pi k/5}$ for $k = 1, \ldots, 4$ | 4 at the origin | $\vert z \vert \gt 0$ | MT1 1D |
| $y[n] = 0.5y[n-1] + x[n] + x[n-1]$ | $-1$ | $0.5$ | $\vert z \vert \gt 0.5$, stable | MT2 1A |
| $\frac{1 - \frac{1}{2}z^{-1}}{1 + \frac{1}{16}z^{-2}} = \frac{z(z - \frac{1}{2})}{(z + j/4)(z - j/4)}$ | 0 and $\tfrac{1}{2}$ | $\pm j/4$ | $\vert z \vert \gt 1/4$ | L5 |
| PS05 5.28's cascade | $e^{\pm j\pi/3}$ and $-1.1765$ | $0.9e^{\pm j\pi/3}$ and $-0.85$ | $\vert z \vert \gt 0.9$ | PS05 5.28 |
| $h[n] = (0.9)^n \cos(\pi n/4) u[n]$ | 0 and $0.45\sqrt{2} \approx 0.636$ | $0.9e^{\pm j\pi/4}$ | $\vert z \vert \gt 0.9$ | PS04 3.44c |

MT2 1A's impulse response is $h[n] = (0.5)^n u[n] + (0.5)^{n-1} u[n-1]$.

### 4.2 Reading the magnitude off the plot

[L8, L9, PS05 5.28c]

$$
H(z) = b_0 \frac{\prod_k \left(1 - c_k z^{-1}\right)}{\prod_k \left(1 - d_k z^{-1}\right)} \quad \Longrightarrow \quad \left\vert H(e^{j\omega}) \right\vert = \vert b_0 \vert \frac{\prod_k \left\vert e^{j\omega} - c_k \right\vert}{\prod_k \left\vert e^{j\omega} - d_k \right\vert}
$$

Each factor is the length of the vector from a zero or a pole to the point $e^{j\omega}$ on the unit circle [L8, L9].

- A zero makes a valley at its angle, deeper as it nears the circle. A zero on the circle makes an exact null [L9].
- A pole makes a peak, taller and narrower as it nears the circle, lower and wider as it nears the origin [L9].
- Poles and zeros at the origin don't change the shape of the magnitude [L9].
- A pole just inside the circle, next to a zero on it, makes a sharp notch [PS05 5.28c].

**First-order and second-order building blocks**

| Factor | Magnitude | Shape | Source |
|---|---|---|---|
| $1 - a z^{-1}$ with $0 \lt a \lt 1$ | $1 - a$ at DC, $1 + a$ at π | highpass, valley at 0 | L8, L9 |
| $\frac{1}{1 - a z^{-1}}$ with $0 \lt a \lt 1$ | $\frac{1}{1 - a}$ at DC, $\frac{1}{1 + a}$ at π | lowpass, peak at 0 | L9 |
| $\frac{1}{1 - a z^{-1}}$ with $a \lt 0$ | peak at π | highpass | L9 |
| $1 - z^{-1}$ | $2\left\vert \sin(\omega/2) \right\vert$ | highpass, null at DC | MT1 2 |
| $1 + z^{-1}$ | $2\left\vert \cos(\omega/2) \right\vert$ | lowpass, null at π | Derived |
| $1 - 2r\cos(\theta) z^{-1} + r^2 z^{-2}$ | valleys at $\pm\theta$, nulls if $r = 1$ | notch or bandstop | L9 |
| $\frac{1}{1 - 2r\cos(\theta) z^{-1} + r^2 z^{-2}}$ | peaks at $\pm\theta$ | resonator, bandpass | L9 |

The magnitude of a first-order factor with real a is monotone on $0 \lt \omega \lt \pi$ [Derived; integrals note, Section 2.6].

**Examples**

- Lecture 9: $1 + \tfrac{1}{4}z^{-2} = \left(1 - \tfrac{1}{2}e^{j\pi/2}z^{-1}\right)\left(1 - \tfrac{1}{2}e^{-j\pi/2}z^{-1}\right)$ has zeros at $\pm j/2$. Its magnitude has valleys of 0.75 at $\pm\pi/2$ and peaks of 1.25 at 0 and π. Its impulse response $[1, 0, \tfrac{1}{4}]$ is not symmetric, so it does not have linear phase.
- Lecture 9's IIR sketch: poles just inside the circle near the angles $\pm\pi/8$ and $\pm\pi/4$, four zeros at the origin and one at $-1$ give sharp peaks near those angles and a null at π.
- PS05 5.28: a notch at $\pi/3$, from zeros on the circle with poles at $0.9e^{\pm j\pi/3}$ just inside. Note also that $1.1765 \approx 1/0.85$, so the remaining pair is an all-pass factor times a constant [Derived]:

$$
\frac{1 + \frac{1}{0.85} z^{-1}}{1 + 0.85 z^{-1}} = \frac{1}{0.85} \cdot \frac{z^{-1} + 0.85}{1 + 0.85 z^{-1}}
$$

Its magnitude is $1/0.85 \approx 1.18$ at every frequency. The official solution says the pair roughly cancels near π; in fact the whole magnitude response is the notch's shape scaled by 1.18.

### 4.3 What a rational filter cannot do

[L5, L9, L10, L11]

- A filter with finitely many poles and zeros has a magnitude that wiggles between peaks and valleys. It cannot be flat, or a straight line with a slope, over any band.
- So the ideal lowpass is not rational, and it has no bound on the multiplications per output.
- The one exception is the all-pass filter, which is flat over the whole band $-\pi \le \omega \le \pi$ [L10].
- Flatness over a band and steep transitions are the costly behaviors, and when they are extreme no rational filter achieves them [L5].
- Steepness takes fewer poles than zeros, which is why IIR filters tend to cost less for the same magnitude specification [L11].

---

## 5. Phase delay and group delay

### 5.1 Definitions and meaning

[L5, L6, L7, L8, PS04 5.63]

$$
\tau_p(\omega) = -\frac{\arg H(e^{j\omega})}{\omega} \qquad \tau_g(\omega) = -\frac{d}{d\omega} \arg H(e^{j\omega}) \qquad H(e^{j\omega_0}) e^{j\omega_0 n} = \left\vert H(e^{j\omega_0}) \right\vert e^{j\omega_0 \left(n - \tau_p(\omega_0)\right)}
$$

- The magnitude sets the gain at each frequency and the phase sets the delay [L5, L6]. The phase delay at $\omega_0$ may be fractional [L6].
- For a narrowband input $s[n]\cos(\omega_0 n)$, the envelope is delayed by $\tau_g(\omega_0)$ and the carrier by $\tau_p(\omega_0)$ [PS04 5.63].
- Fractional delay [L6]: delaying $x[n]$ by a real $t_0$ keeps the magnitude and subtracts $\omega t_0$ from the phase. The delayed impulse is $\frac{\sin\left(\pi(n - t_0)\right)}{\pi(n - t_0)}$.

### 5.2 Linear phase and constant group delay

[L6, L7, L8, MT2 1D, PS06 5.46]

- Linear phase, $\arg H = -\alpha\omega$, delays every frequency by the same α. If also $\vert H \vert = 1$, the output is the input delayed by α [L6, L7].
- Generalized linear phase, $-\alpha\omega + \beta$, has constant group delay α but a phase delay $\alpha - \beta/\omega$ that varies [L7, PS06 5.46].
- So the group delay equals the phase delay only if the phase line passes through the origin [L7]. MT2 1D: a constant phase delay of 0.75 means $\arg H = -0.75\omega$, so $\tau_g = 0.75$ too.
- Lecture 7's example of constant group delay without constant phase delay: a real filter whose phase is $-\alpha\omega + \phi_0$ for $\omega \gt 0$ and $-\alpha\omega - \phi_0$ for $\omega \lt 0$, odd as a real filter's phase must be.
- Constant group delay is the more flexible design target, because only a limited class of filters has constant phase delay [L7, L8].

### 5.3 Reading the group delay off h[n]

[L8, MT1 1C, PS06 5.19]

If $h[n]$ is symmetric or antisymmetric about its midpoint, its group delay is constant and equal to the center of symmetry: $(n_1 + n_2)/2$ for support $n_1 \le n \le n_2$, which is $M/2$ when the support starts at 0. PS06 5.19's cases:

| Impulse response | Symmetry | Support | Group delay |
|---|---|---|---|
| $\delta[n] + \delta[n-4]$ | symmetric | 0 to 4 | 2 |
| $[-1, 1, 2, 2, 1, -1]$ | symmetric | −1 to 4 | 1.5 |
| $\delta[n-1] - \delta[n-3]$ | antisymmetric | 1 to 3 | 2 |
| $[1, 0, 3, -1, 2, -1, 3, 0, 1]$ | symmetric | −1 to 7 | 3 |
| $[-1, 2, 0, -2, 1]$ | antisymmetric | 1 to 5 | 3 |
| eight ones | symmetric | 0 to 7 | 3.5 |

- Where a real amplitude changes sign, the phase jumps by π. The group delay ignores the jump [L8, PS04 2.55c].
- Where $H = 0$ the phase is irrelevant, so take the group delay there to be the constant around it [L8].

### 5.4 Group delay of poles, zeros and all-pass factors

[Derived, Text 5.3; integrals note, Section 2.2]

Group delays add in a cascade, and a pole contributes the negative of the same zero.

- A zero on the unit circle contributes exactly $\tfrac{1}{2}$, and a zero pair at c and $1/c^{\ast}$ contributes exactly 1. A factor $z^{-1}$ contributes 1.
- A real pole at a contributes $\frac{a}{1 - a}$ at $\omega = 0$.
- A first-order all-pass with its pole at $re^{j\theta}$ has $\tau_g(\omega) = \frac{1 - r^2}{1 + r^2 - 2r\cos(\omega - \theta)} \gt 0$, peaking at $\frac{1 + r}{1 - r}$ when $\omega = \theta$.

---

## 6. Generalized linear phase: Types I–IV

### 6.1 The four types

[Sheet, L8, PS05 5.37, PS06 5.57, MT2 3B, Text 5.7]

The sheet gives only the length and the symmetry. The rest:

$$
H(e^{j\omega}) = A(e^{j\omega}) e^{-j\alpha\omega + j\beta} \qquad \alpha = \frac{M}{2} \qquad A(e^{j\omega}) \text{ real, possibly negative}
$$

| Type | Symmetry | Length N | Order M | β | $A(e^{j\omega})$ is a sum of | Forced zeros | Cannot be |
|---|---|---|---|---|---|---|---|
| I | $h[n] = h[M-n]$ | odd | even | 0 | $\cos(\omega k)$ | none | no restriction |
| II | $h[n] = h[M-n]$ | even | odd | 0 | $\cos\left(\omega(k - \tfrac{1}{2})\right)$ | $z = -1$ | highpass, bandstop |
| III | $h[n] = -h[M-n]$ | odd | even | $\pi/2$ | $\sin(\omega k)$ | $z = 1$ and $z = -1$ | lowpass, highpass, bandstop |
| IV | $h[n] = -h[M-n]$ | even | odd | $\pi/2$ | $\sin\left(\omega(k - \tfrac{1}{2})\right)$ | $z = 1$ | lowpass, bandstop |

- The coefficients [PS06 5.57]: Type I's coefficient for $k = 0$ is $h[M/2]$. The others are $2h[M/2 - k]$ for Types I and III, and $2h\left[\tfrac{M+1}{2} - k\right]$ for Types II and IV. In Type III the middle sample is forced to 0.
- The forced zeros come from $H(z) = \pm z^{-M} H(z^{-1})$ at $z = \pm 1$ [MT2 3B, Text 5.7.3].
- Zeros come in groups: $z_0$ with $1/z_0$ and, for real h, with $z_0^{\ast}$ and $1/z_0^{\ast}$. A zero off the unit circle and off the real axis brings three others [Text 5.7.3].

### 6.2 Small cases to recognize

| $h[n]$ | $H(e^{j\omega})$ | Type, group delay | Source |
|---|---|---|---|
| $[a, b, a]$ | $e^{-j\omega}(b + 2a\cos\omega)$ | I, 1 | L12, PS07 |
| $[a, b, c, b, a]$ | $e^{-j2\omega}(c + 2b\cos\omega + 2a\cos 2\omega)$ | I, 2 | L8, L12 |
| $[a, b, b, a]$ | $e^{-j3\omega/2}\left(2a\cos(3\omega/2) + 2b\cos(\omega/2)\right)$ | II, 1.5 | L8 |
| $[a, b, 0, -b, -a]$ | $j e^{-j2\omega}(2a\sin 2\omega + 2b\sin\omega)$ | III, 2 | L8 |
| $\frac{1}{\sqrt{2}}[1, 0, -1]$ | $j\sqrt{2} e^{-j\omega}\sin\omega$ | III, 1 | PS05 5.37 |

PS05 5.37 runs the Type III case backward: generalized linear phase with $H(e^{j0}) = H(e^{j\pi}) = 0$ and unit energy forces $h[n] = \frac{1}{\sqrt{2}}\left(\delta[n] - \delta[n-2]\right)$, a bandpass with peak $\sqrt{2}$ at $\pi/2$.

### 6.3 Modulation by (−1)^n, and cascades

**Modulation** [MT2 3B, PS05 5.25, PS05 5.58]

$$
(-1)^n h[n] \longleftrightarrow H(e^{j(\omega - \pi)}) \qquad (-1)^n h[n] \longleftrightarrow H(-z)
$$

- The passband moves by π, so lowpass and highpass swap. An ideal lowpass with cutoff $\pi/4$ becomes a highpass passing $3\pi/4 \le \vert\omega\vert \le \pi$ [PS05 5.25a].
- Every pole and zero is reflected through the origin [PS05 5.25b].
- With M even, Type I stays Type I and Type III stays Type III. With M odd, $(-1)^{M-n} = -(-1)^n$, so symmetry flips: Type II becomes Type IV and Type IV becomes Type II [MT2 3B, PS05 5.58].
- MT2 3B: a Type II lowpass becomes a Type IV highpass.
- PS05 5.58 asks which lowpass types give a symmetric highpass. Only Type I works; Section 16 explains why the official answer's Type IV fails.

**Cascades** [PS06 5.46]. Orders add, delays add, and the β's add:

$$
H_1(e^{j\omega}) H_2(e^{j\omega}) = A_1 A_2 e^{-j\omega(M_1 + M_2)/2} e^{j(\beta_1 + \beta_2)}
$$

Symmetric with symmetric is symmetric, symmetric with antisymmetric is antisymmetric, and antisymmetric with antisymmetric is symmetric, because $e^{j\pi} = -1$ is absorbed into the real amplitude. PS06 5.46 cascades a symmetric filter of even order with an antisymmetric one of odd order. The result is antisymmetric with odd order $M_1 + M_2$: Type IV, with $\tau_g = (M_1 + M_2)/2$.

### 6.4 Building an impulse response with a given delay

[L7, L8, L10, L11, MT1 1C]

For a constant group delay τ, take the support $0 \le n \le 2\tau$, so the length is $2\tau + 1$, and make $h[n]$ symmetric or antisymmetric about τ. A half-integer τ needs an even length (Type II or IV), and an integer τ needs an odd length (Type I or III). MT1 1C, with $\tau = 2.5$: $h[n] = \tfrac{1}{6}\left(u[n] - u[n-6]\right)$.

The filters with constant group delay are exactly the FIR filters whose real impulse responses are even or odd about their midpoints [L7, L8]. Causal IIR filters can't have it [L10, L11].

---

## 7. All-pass and minimum-phase filters

### 7.1 First-order all-pass

[L10, L11, PS05 5.28c]

$$
H_{ap}(z) = \frac{z^{-1} - a^{\ast}}{1 - a z^{-1}} \qquad y[n] = a y[n-1] + x[n-1] - a^{\ast} x[n] \qquad \text{pole at } a \text{ and zero at } 1/a^{\ast}
$$

- Why the magnitude is 1 [L10, L11]: $e^{-j\omega} - a^{\ast} = e^{-j\omega}\left(1 - a^{\ast}e^{j\omega}\right)$, and $1 - a^{\ast}e^{j\omega}$ is the conjugate of the denominator $1 - a e^{-j\omega}$. A number over its conjugate has magnitude 1.
- Lecture 10's example, $a = \tfrac{1}{2}$: $H(z) = \frac{z^{-1} - \frac{1}{2}}{1 - \frac{1}{2}z^{-1}}$, with its zero at 2 and its pole at $\tfrac{1}{2}$, and $y[n] = \tfrac{1}{2} y[n-1] + x[n-1] - \tfrac{1}{2} x[n]$. It is IIR, so it does not have generalized linear phase.
- A complex a gives complex coefficients, so the filter is not real [L11].
- The trivial all-pass is $h[n] = a\delta[n]$ [L10].

### 7.2 Real all-pass filters

[L11]

Pair each complex pole with its conjugate. The poles and zeros then form conjugate-reciprocal pairs:

$$
\frac{(z^{-1} - a^{\ast})(z^{-1} - a)}{(1 - a z^{-1})(1 - a^{\ast} z^{-1})} = \frac{\vert a \vert^2 - 2\mathrm{Re}(a) z^{-1} + z^{-2}}{1 - 2\mathrm{Re}(a) z^{-1} + \vert a \vert^2 z^{-2}}
$$

$$
y[n] = 2\mathrm{Re}(a) y[n-1] - \vert a \vert^2 y[n-2] + \vert a \vert^2 x[n] - 2\mathrm{Re}(a) x[n-1] + x[n-2]
$$

- Every coefficient is real. The general real all-pass is a product of such pairs and of real first-order sections $\frac{z^{-1} - b_k}{1 - b_k z^{-1}}$.
- A quick check [Derived]: in a real all-pass filter, the numerator's coefficients are the denominator's in reverse order.

### 7.3 Phase and group delay of an all-pass

[Text 5.5, Derived]

- A causal, stable all-pass has positive group delay at every frequency. Section 5.4 has the first-order formula.
- Lecture 10's example has $\tau_g(0) = 3$ and $\tau_g(\pi) = \tfrac{1}{3}$. Since $H(e^{j0}) = 1$ and $H(e^{j\pi}) = -1$, its phase falls from 0 to $-\pi$.
- In general, a real all-pass of order N has its phase fall by $N\pi$ between $\omega = 0$ and $\omega = \pi$ [Derived].
- PS02 2.41's system has unit magnitude and phase $-\omega/3 - \pi/2$, so constant group delay $\tfrac{1}{3}$ but phase delay $\tfrac{1}{3} + \frac{\pi}{2\omega}$. It is an ideal system, not a rational one: a causal all-pass with a pole away from the origin is IIR and cannot have generalized linear phase [L10].

### 7.4 Minimum phase

[Text 5.2.2, Text 5.6, PS11 P3, L20]

- Minimum phase: all poles and zeros strictly inside the unit circle. Maximum phase: all of them outside.
- Every rational filter splits as $H(z) = H_{\min}(z) H_{ap}(z)$. Move each zero c that is outside the circle to $1/c^{\ast}$ and scale by $\vert c \vert$; the all-pass factor absorbs the difference, so $H_{\min}$ has the same magnitude as H.
- Example [Derived]: $1 - 2z^{-1} = (2 - z^{-1}) \cdot \frac{1 - 2z^{-1}}{2 - z^{-1}}$. So $h[n] = [1, -2]$ and $h_{\min}[n] = [2, -1]$ have the same magnitude; with a single zero, the minimum-phase version is the time reversal.
- Among filters with the same magnitude, the minimum-phase one has the least group delay and puts its energy earliest. It is also the only one with a causal, stable inverse $1/H(z)$, whose poles are its zeros.
- Minimum phase gives a causal complex cepstrum, which is where it shows up in Problem 3 (Section 13.3).

---

## 8. Specifications, and FIR or IIR

### 8.1 The lowpass specification

[L5, L11, L12, IIR deck]

- Passband $0 \le \omega \le \omega_p$: the magnitude stays within $1 \pm \delta_p$. Stopband $\omega_s \le \omega \le \pi$: the magnitude stays at or below $\delta_s$. The transition band $\omega_p \lt \omega \lt \omega_s$ is "don't care", and the cutoff $\omega_c$ lies inside it. Lecture 11's example: $\delta_p = 0.05$ and $\delta_s = 0.1$.
- The design problem [L11]: given specifications on $\vert H \vert$ and $\arg H$, find a difference equation, with numerical values for its stored coefficients, that meets them at a reasonable cost in multiplications per output.
- What makes it hard [L5, L11]: flatness in the passband, flatness in the stopband, and steepness in the transition.

### 8.2 FIR or IIR

[L11]

| Phase requirement | Example | Use | Why |
|---|---|---|---|
| constant group delay | image processing | FIR with generalized linear phase | IIR filters cannot give constant group delay |
| don't care | audio | IIR | steepness needs fewer poles than zeros, so IIR costs less for the same magnitude specs |

The course teaches one method of each kind [L11]: optimal FIR design, which goes by the names Parks–McClellan, minimax, Chebyshev and equiripple (Section 9), and IIR design with the bilinear transformation (Section 10).

---

## 9. Optimal (minimax) FIR design

### 9.1 The Type I amplitude is a polynomial in cos ω

[Sheet, L12, L13, FIR deck, PS07]

For length $N = 2L + 1$ the midpoint is L, and:

$$
H(e^{j\omega}) = R(\omega) e^{-jL\omega} \qquad R(\omega) = h[L] + 2\sum_{k=1}^{L} h[L-k] \cos(k\omega) = \sum_{k=0}^{L} d_k \cos^k\omega = P(\cos\omega)
$$

The sheet's Chebyshev recursion, $\Gamma_0(x) = 1$, $\Gamma_1(x) = x$ and $\Gamma_n(x) = 2x\Gamma_{n-1}(x) - \Gamma_{n-2}(x)$, with $\cos(k\omega) = \Gamma_k(\cos\omega)$, does the conversion:

$$
\Gamma_2(x) = 2x^2 - 1 \qquad \Gamma_3(x) = 4x^3 - 3x \qquad \Gamma_4(x) = 8x^4 - 8x^2 + 1
$$

The two cases to have ready [L12, PS07; the conversions back to h are Derived]:

- 3 points, $L = 1$: $P(x) = h[1] + 2h[0]x$, so $h[0] = h[2] = d_1/2$ and $h[1] = d_0$.
- 5 points, $L = 2$: $P(x) = \left(h[2] - 2h[0]\right) + 2h[1]x + 4h[0]x^2$, so $h[0] = h[4] = d_2/4$, $h[1] = h[3] = d_1/2$ and $h[2] = d_0 + d_2/2$.

$R(\omega)$ is real and may be negative, so in the stopband the requirement is $-\delta_s \le R \le \delta_s$ [L12].

### 9.2 The approximation problem

[Sheet, L13, FIR deck]

With $x = \cos\omega$ the bands swap ends: the passband becomes $[\cos\omega_p, 1]$ and the stopband becomes $[-1, \cos\omega_s]$.

$$
E(x) = W(x)\left[D(x) - P(x)\right] \qquad \Vert E \Vert = \max_{x \in I_C} \vert E(x) \vert \qquad I_C = [-1, \cos\omega_s] \cup [\cos\omega_p, 1]
$$

- The desired response D is 1 on the passband and 0 on the stopband.
- For equal ripples, $W = 1$. For $\delta_s = \alpha\delta_p$, use $W = 1$ in the passband and $W = 1/\alpha$ in the stopband; Lecture 13's example has $\alpha = 2$, so $W = \tfrac{1}{2}$ [L13]. Then $\delta_p = \Vert E \Vert$ and $\delta_s = \alpha\Vert E \Vert$.

**Alternation theorem** [Sheet]. P is the unique order-L minimizer of $\Vert E \Vert$ if and only if E has at least $L + 2$ alternations: points $x_1 \lt x_2 \lt \cdots \lt x_{L+2}$ in $I_C$ with $\vert E(x_i) \vert = \Vert E \Vert$ and $E(x_{i+1}) = -E(x_i)$.

### 9.3 Counting alternations

[L13, MT2 2B, FIR deck, Text 7.7]

- The candidates are the interior extrema of P, where $dP/dx = 0$, of which there are at most $L - 1$, plus the four band edges $-1$, $\cos\omega_s$, $\cos\omega_p$ and 1. That makes $L + 3$ candidates.
- So the optimum has $L + 2$ or $L + 3$ alternations; the second case is called extraripple.
- MT2 2B: a 5-point optimal Type I lowpass has $L = 2$, so at most 5 alternations.
- $\omega = 0$ and $\omega = \pi$ are always extrema of $R(\omega)$, because $\frac{dR}{d\omega} = -\sin\omega \cdot P'(\cos\omega)$ [Derived]. The band edges $\omega_p$ and $\omega_s$ are always alternation points [Text 7.7].
- The optimal filter is equiripple: its ripples are equal within each band [FIR deck, L13].

### 9.4 Solving a small design by hand

[L13, PS07]

1. Write $R(\omega) = P(\cos\omega)$ with unknown coefficients, and map the bands to x.
2. List the candidates. For $L \le 1$, P has no interior extrema, so only the four band edges are candidates.
3. Pick $L + 2$ of them, band edges first, and set $D(x_i) - P(x_i) = \pm\delta$ with alternating signs, dividing by W where it isn't 1.
4. Solve the $L + 2$ linear equations for the $L + 1$ coefficients and δ.
5. Check that $\vert E(x) \vert \le \delta$ on all of $I_C$. If not, try another set of points.
6. Convert back to $h[n]$ (Section 9.1).

**Lecture 13's toy example.** $N = 1$, so $L = 0$; $\omega_p = \pi/6$, $\omega_s = \pi/3$ and $\delta_p = \delta_s$. $P(x) = a$ is a constant, so only the inner edges matter, and $a = 0.5$ gives $E(0.5) = -0.5$ and $E(\sqrt{3}/2) = +0.5$. So $\delta = 0.5$ and $h[n] = 0.5\delta[n]$. Lecture 12 makes the same point: a 1-point filter can meet a lowpass spec if $\delta_p \ge 0.5$ and $\delta_s \ge 0.5$.

**PS07.** $N = 3$, so $L = 1$. The passband $[0, \pi/3]$ becomes $[0.5, 1]$ and the stopband $[\pi/2, \pi]$ becomes $[-1, 0]$. With $P(x) = b + ax$ and the points $-1$, 0 and 0.5:

$$
0 - (b - a) = \delta \qquad 0 - b = -\delta \qquad 1 - (b + 0.5a) = \delta \quad \Longrightarrow \quad \delta = \tfrac{1}{3} \qquad a = \tfrac{2}{3} \qquad b = \tfrac{1}{3}
$$

So $h[1] = b = \tfrac{1}{3}$ and $h[0] = h[2] = a/2 = \tfrac{1}{3}$: the 3-point moving average, with group delay 1. Practice problem 4 moves the stopband edge and gets an extraripple filter.

### 9.5 Estimating the order

[L13, FIR deck, Text 7.7]

$$
N \approx \frac{-10\log_{10}(\delta_p \delta_s) - 13}{2.324 \Delta\omega} \qquad \Delta\omega = \omega_s - \omega_p
$$

- Round up. Lecture 13 introduces the formula as giving N, the length, but the slide labels its result the estimated order, and the textbook's version gives the order M, which makes the length $M + 1$. Say which one you mean.
- The estimate depends only on $\delta_p \delta_s$ and the transition width, not on where the band sits; halving $\Delta\omega$ doubles it [Derived].
- Example [Derived], with Lecture 11's ripples $\delta_p = 0.05$ and $\delta_s = 0.1$ and $\Delta\omega = 0.1\pi$: $\frac{23.01 - 13}{0.730} = 13.7$, so 14.

---

## 10. IIR design: bilinear transformation and Butterworth

### 10.1 What the bilinear transformation does

[Sheet, IIR deck, Text 7.2.2]

$$
H(z) = H_B\left(\frac{1 - z^{-1}}{1 + z^{-1}}\right) \qquad H(e^{j\omega}) = H_B\left(j\tan(\omega/2)\right) \qquad z = \frac{1 + s}{1 - s}
$$

- On the unit circle, $\Omega = \tan(\omega/2)$ and $\omega = 2\arctan\Omega$. DC maps to DC, $H(e^{j0}) = H_B(j0)$, and $\Omega = \infty$ maps to $\omega = \pi$, $H(e^{j\pi}) = H_B(j\infty)$.
- The left half of the s-plane maps inside the unit circle, so a stable analog filter gives a stable digital filter.
- The whole analog frequency axis is squeezed into $0 \le \omega \le \pi$, so there is no aliasing; the price is frequency warping. For small ω, $\Omega \approx \omega/2$ [Derived].
- The sheet's form is the textbook's with $T_d = 2$. In general $s = \frac{2}{T_d} \cdot \frac{1 - z^{-1}}{1 + z^{-1}}$ [Text 7.2.2].
- Generalized linear phase is not required, and a causal IIR filter couldn't have it anyway [IIR deck, L11].

### 10.2 The three steps

[IIR deck]

1. **Translate** the digital specs to analog ones: keep $\delta_p$ and $\delta_s$, and move the band edges to $\tan(\omega_p/2)$ and $\tan(\omega_s/2)$.
2. **Solve** for the analog Butterworth filter, meaning its order N and cutoff $\omega_c$, from two solve points.
3. **Apply** the bilinear transformation to $H_B(s)$, and read the difference equation off $H(z)$.

**Solve step**

$$
\left\vert H_B(j\Omega) \right\vert^2 = \frac{1}{1 + (\Omega/\omega_c)^{2N}} \qquad \left(\frac{\tan(\omega_p/2)}{\omega_c}\right)^{2N} = \frac{1}{(1 - \delta_p)^2} - 1 \qquad \left(\frac{\tan(\omega_s/2)}{\omega_c}\right)^{2N} = \frac{1}{\delta_s^2} - 1
$$

Dividing one equation by the other eliminates $\omega_c$. Round N up:

$$
N = \left\lceil \frac{\log\left( \left(1/\delta_s^2 - 1\right) / \left(1/(1 - \delta_p)^2 - 1\right) \right)}{2\log\left(\tan(\omega_s/2) / \tan(\omega_p/2)\right)} \right\rceil
$$

Then get $\omega_c$ from the passband equation, which meets the passband exactly and beats the stopband, or from the stopband equation, which does the reverse. The Butterworth magnitude falls monotonically and equals $1/\sqrt{2}$ at $\Omega = \omega_c$, which the transformation moves to $\omega = 2\arctan\omega_c$ [Text 7.3, Derived].

**Apply step** [IIR deck, Text 7.3]

$$
H_B(s) = \frac{\omega_c^N}{(s - s_0)(s - s_1) \cdots (s - s_{N-1})} \qquad s_k = \omega_c e^{j\pi(2k + N + 1)/(2N)} \qquad k = 0, 1, \ldots, N-1
$$

- The poles are equally spaced on the left half of the circle of radius $\omega_c$, $\pi/N$ apart. For odd N, one of them is $-\omega_c$.
- The digital poles are $z_k = \frac{1 + s_k}{1 - s_k}$, all inside the unit circle. The N zeros of $H_B$ at $s = \infty$ become N zeros at $z = -1$, so $H(z)$ has the factor $(1 + z^{-1})^N$ [Derived].
- The slide's numerator is $(-\omega_c)^N$, which gives a DC gain of $-1$ for odd N. The magnitude is the same; see Section 16.

### 10.3 Worked example

[Derived from the IIR deck's procedure; checked numerically]

Specs: passband edge $\omega_p = \pi/2$ with $1 - \delta_p = 1/\sqrt{2}$, and stopband edge $\omega_s = 2\pi/3$ with $\delta_s = 1/\sqrt{10} \approx 0.316$.

1. Translate: $\tan(\pi/4) = 1$ and $\tan(\pi/3) = \sqrt{3}$.
2. Solve: $(1/\omega_c)^{2N} = 2 - 1 = 1$ and $(\sqrt{3}/\omega_c)^{2N} = 10 - 1 = 9$. Dividing gives $3^N = 9$, so $N = 2$, and then $\omega_c = 1$.
3. Apply: the poles are $e^{j3\pi/4}$ and $e^{j5\pi/4}$, so $H_B(s) = \frac{1}{s^2 + \sqrt{2}s + 1}$. Substitute $s = \frac{1 - z^{-1}}{1 + z^{-1}}$ and multiply through by $(1 + z^{-1})^2$:

$$
H(z) = \frac{(1 + z^{-1})^2}{(1 - z^{-1})^2 + \sqrt{2}(1 - z^{-1})(1 + z^{-1}) + (1 + z^{-1})^2} = \frac{(1 + z^{-1})^2}{(2 + \sqrt{2}) + (2 - \sqrt{2}) z^{-2}}
$$

$$
H(z) = 0.2929 \cdot \frac{1 + 2z^{-1} + z^{-2}}{1 + 0.1716 z^{-2}} \qquad y[n] = -0.1716 y[n-2] + 0.2929\left(x[n] + 2x[n-1] + x[n-2]\right)
$$

- $0.2929 = 1/(2 + \sqrt{2})$ and $0.1716 = 3 - 2\sqrt{2}$.
- Poles at $\pm j(\sqrt{2} - 1) \approx \pm 0.414j$, and a double zero at $z = -1$.
- Check: the magnitude is 1 at DC, $1/\sqrt{2}$ at $\pi/2$, $1/\sqrt{10}$ at $2\pi/3$, and 0 at π.
- Cost: 2 multiplications per output, if you form $x[n] + 2x[n-1] + x[n-2]$ with additions.

### 10.4 First order in closed form

[Derived]

With $N = 1$, $H_B(s) = \frac{\omega_c}{s + \omega_c}$, and the transformation gives:

$$
H(z) = \frac{\omega_c}{1 + \omega_c} \cdot \frac{1 + z^{-1}}{1 - \frac{1 - \omega_c}{1 + \omega_c} z^{-1}} \qquad y[n] = \frac{1 - \omega_c}{1 + \omega_c} y[n-1] + \frac{\omega_c}{1 + \omega_c}\left(x[n] + x[n-1]\right)
$$

- With $\omega_c = 1$, a cutoff at $\omega = \pi/2$, the pole lands on the origin: $H(z) = \tfrac{1}{2}(1 + z^{-1})$, an FIR filter with magnitude $\cos(\omega/2)$. That matches Butterworth because $\frac{1}{1 + \tan^2(\omega/2)} = \cos^2(\omega/2)$.
- MT2 1A's filter, $\frac{1 + z^{-1}}{1 - 0.5z^{-1}}$, is exactly 4 times this design with $\omega_c = 1/3$: a lowpass with DC gain 4, a null at π, and its $1/\sqrt{2}$ point at $\omega = 2\arctan(1/3) \approx 0.205\pi$.

---

## 11. Filtering and plotting with the DFT

[L16, PS08 8.8, PS09 8.30]

**FIR filtering with the DFT.** For x of length $L_x$ and h of length $L_h$, the inverse DFT of $X[k]H[k]$ equals $y[n] = x[n] \ast h[n]$ if $N \ge L_x + L_h - 1$.

- For smaller N, the product is the DFT of y with its extra points wrapped around and added to the first N points, $\sum_r y[n + rN]$ for $0 \le n \le N-1$ [L16].
- Lecture 16: four ones convolved with three ones give $[1, 2, 3, 3, 2, 1]$, six points. With $N = 5$ the last point wraps onto $n = 0$, giving $[2, 2, 3, 3, 2]$. A 300-point signal and a 100-point filter need $N \ge 399$.
- PS09 8.30: supports $21 \le n \le 31$ and $18 \le n \le 31$ give y on $39 \le n \le 62$. A 32-point circular convolution returns $y[n + 32]$ for $7 \le n \le 30$ and 0 elsewhere; $N = 63$ is the smallest length that returns y itself.

**Plotting a frequency response** [L16]. The N-point DFT of an N-point h gives the samples $H(e^{j2\pi k/N})$.

- FIR: zero-pad to a larger N for a denser plot. The 50-point and 100-point DFTs of a 50-point h hold the same information.
- IIR: h never ends, so take the DFT of h wrapped around itself, $g[n] = \sum_r h[n + rN]$. For $h[n] = (1/2)^n u[n]$ and $N = 3$, $g = [8/7, 4/7, 2/7]$ and $G[k] = \frac{1}{1 - \frac{1}{2}e^{-j2\pi k/3}} = H(e^{j2\pi k/3})$. In general $a^n u[n]$ wraps to $a^n/(1 - a^N)$ [PS08 8.8].
- Lecture 16's takeaway: an N-point DFT with N long enough is how the frequency response of a designed filter, IIR or FIR, is plotted. The FFT makes it cheap, about $N\log_2 N$ operations instead of $N^2$.

---

## 12. Filters around downsampling

[Sheet, L17, Text 4.6]

The sheet gives downsampling by M. The filters that go with it are textbook only, so they are lower priority.

- Downsampling by M aliases unless $X(e^{j\omega}) = 0$ for $\pi/M \le \vert\omega\vert \le \pi$. The decimation filter in front of it is an ideal lowpass with gain 1 and cutoff $\pi/M$.
- Upsampling by L gives $X(e^{j\omega L})$, which has images. The interpolation filter after it is an ideal lowpass with gain L and cutoff $\pi/L$.
- A rate change by L/M is: upsample by L, one lowpass with gain L and cutoff $\min(\pi/L, \pi/M)$, then downsample by M.
- Filtering followed by downsampling is how the discrete TDFT and the wavelet tree work (Section 13).

---

## 13. Filters inside the Problem 3 topics

### 13.1 The TDFT is a filter bank

[Sheet, L19, L23, L25, PS10 P2–P4]

$$
X_w[n, \omega_0) = x[n] \ast h_{\omega_0}[n] \qquad h_{\omega_0}[n] = w[-n] e^{j\omega_0 n} \longleftrightarrow W(e^{j(\omega_0 - \omega)})
$$

- Each row is $x[n]$ through a bandpass filter centered at $\omega_0$. All rows have the same bandwidth, set by the window: about $4\pi/N_w$ for a rectangle. A longer window gives narrower bands, which is better frequency resolution and worse time resolution [L19, L25].
- The filter is noncausal: $w[-n]$ lives on $-(N_w - 1) \le n \le 0$ [PS10 P2].
- PS10 P2: $w[n] = n\left(u[n] - u[n-4]\right)$ and $\omega_0 = 0$ give the filter $q[n] = w[-n] = 3\delta[n+3] + 2\delta[n+2] + \delta[n+1]$.
- PS10 P3: a 4-point rectangle at $\omega_0 = \pi/2$ has magnitude $\left\vert \frac{\sin 2\omega}{\sin(\pi/4 - \omega/2)} \right\vert$, with peak 4 at $\pi/2$ and nulls at 0, π and $-\pi/2$: a bandpass around $\pi/2$.
- Equivalent lowpass form [PS10 P4]: multiply by $e^{-j\omega_0 n}$, filter with $w[-n]$, whose response is $W(e^{-j\omega})$, and multiply by $e^{j\omega_0 n}$.
- Discrete TDFT [L23]: row k is the bandpass filter $H_k(e^{j\omega}) = W(e^{-j(\omega - 2\pi k/M)})$, centered at $2\pi k/M$, followed by downsampling by L.
- Filter-bank summation [L19]: with $L = 1$ and $w[kM] = 0$ for $k \ne 0$, the M rows add up to $M w[0] x[n]$. In filter terms, the M bandpass impulse responses sum to $M w[0] \delta[n]$ [Derived].

### 13.2 Non-uniform banks and the wavelet transform

[L23]

- Generalized TDFT: the window depends on frequency, $X_w^G[n, \omega_0) = x[n] \ast w_{\omega_0}[-n] e^{j\omega_0 n}$, so different rows can have different bandwidths. That is a non-uniform filter bank.
- Constant-Q: center frequency over bandwidth is the same for every filter, $\omega_k / BW_k = Q$. Lecture 23's bank has $H_0$ on $[\pi/2, \pi]$ (center $3\pi/4$, bandwidth $\pi/2$), $H_1$ on $[\pi/4, \pi/2]$ (center $3\pi/8$, bandwidth $\pi/4$), $H_2$ on $[\pi/8, \pi/4]$, and so on, so $Q = 1.5$. The last, lowest filter has the same bandwidth as the one just above it.
- Wavelet transform: a binary tree. Row 1 is a highpass filter and then downsampling by 2 (center $3\pi/4$, bandwidth $\pi/2$). Row 2 is a lowpass filter, downsampling by 2, a highpass filter and downsampling by 2 again (center $3\pi/8$, bandwidth $\pi/4$). The tree repeats on the lowpass branch.
- The condition the slide calls the key to the wavelet transform, and what it calls the mother wavelet:

$$
H_{LPF}(e^{j\omega}) + H_{HPF}(e^{j\omega}) = 1 \qquad h_{LPF}[n] \text{ is the mother wavelet}
$$

- The higher a row's center frequency, the larger its bandwidth, and so the higher its data rate.

### 13.3 Minimum and maximum phase in the cepstrum

[L20, PS11 P2, PS11 P3; main note, Section 3.2]

- A minimum-phase signal (all poles and zeros inside) has a causal complex cepstrum, and a maximum-phase one has an anticausal cepstrum. Each factor $1 - a z^{-1}$ with $\vert a \vert \lt 1$ contributes $-\frac{a^n}{n} u[n-1]$.
- So if $y = x \ast h$ with x maximum phase and h minimum phase, the lifter $u[-n]$ returns $e^{\hat{h}[0]} x[n]$, and the lifter $u[n]$ returns $e^{\hat{x}[0]} h[n]$ [PS11 P3].
- A pure delay is a linear-phase factor, and its cepstrum spreads over every quefrency: $\delta[n - n_0]$ gives $-n_0 (-1)^n / n$ for $n \ne 0$. Remove delays before taking the cepstrum [L20, PS11 P2].

### 13.4 The all-pole model is an IIR filter

[Sheet, L21]

$$
H(z) = \frac{G}{1 + \sum_{k=1}^{P} a_k z^{-k}} \qquad F(z) = 1 + \sum_{k=1}^{P} a_k z^{-k} = \frac{G}{H(z)}
$$

- H has P poles and P zeros at the origin, and the zeros don't shape its magnitude. Its difference equation is $y[n] = G x[n] - \sum_k a_k y[n-k]$, with a minus sign.
- The inverse filter F is FIR, with length $P + 1$. Choosing the $a_k$ to make $e[n] = x[n] \ast f[n]$ look like an impulse is the indirect least-squares fit.
- With $P = 1$: $a_1 = -r[1]/r[0]$ and $G^2 = r[0] - r[1]^2/r[0]$. For $x = [1, \tfrac{1}{2}]$, $a_1 = -0.4$ and $G^2 = 1.05$: one pole at 0.4, a lowpass like the data. For $x = [1, -\tfrac{1}{2}]$, $a_1 = +0.4$, which moves the pole to $-0.4$: a highpass [Derived].
- The autocorrelation method always puts the poles inside the unit circle, so the model is a stable, causal filter [Text Ch. 11].

### 13.5 2-D filters

[Sheet, L22]

- An LSI system computes the sheet's 2-D convolution, and $e^{j(\omega_1 n_1 + \omega_2 n_2)}$ is an eigenfunction: it comes out multiplied by $H(e^{j\omega_1}, e^{j\omega_2})$.
- A separable filter $h_1[n_1] h_2[n_2]$ has the response $H_1(e^{j\omega_1}) H_2(e^{j\omega_2})$. Filtering with it is a 1-D filter along one axis followed by a 1-D filter along the other [Derived].
- The ideal 2-D lowpass with the rectangular passband $\vert\omega_1\vert \le \Omega_1$ and $\vert\omega_2\vert \le \Omega_2$ is separable: $h[n_1, n_2] = \frac{\sin(\Omega_1 n_1)}{\pi n_1} \cdot \frac{\sin(\Omega_2 n_2)}{\pi n_2}$.
- An $N_1 \times N_2$ input and an $M_1 \times M_2$ filter give an $(N_1 + M_1 - 1) \times (N_2 + M_2 - 1)$ output.

### 13.6 Why LTI filters fail on keyboard clicks

[L25]

- Clicks are broadband, from 0 to 8+ kHz, so a lowpass or bandstop filter that removes their frequencies also removes speech formants and consonants.
- A time-invariant filter treats quiet vowels and loud clicks the same way.
- The fix is time-varying: an STFT whose window adapts, about 32 ms during steady speech and about 6 ms around a keystroke, with ML choosing the window length.

---

## 14. If you see this, do that

| The question asks for | Do this | Section |
|---|---|---|
| the output for $e^{j\omega_0 n}$, $(-1)^n$, a cosine or a constant | reduce $\omega_0$ to $(-\pi, \pi]$, check the ROC, evaluate H there | 2.1 |
| the output for a step, or for an input given by $X(z)$ | running sum; or multiply, cancel and invert | 2.2 |
| a filter that removes given sinusoids | zeros on the unit circle at $e^{\pm j\omega_0}$ | 2.4 |
| a difference equation from $H(z)$, or the reverse | cross-multiply, and watch the sign convention | 3.1 |
| an IIR filter with two multiplications per output | $y[n] = a y[n-1] + b x[n]$ | 3.3 |
| an FIR filter with few multiplications, or a recursive FIR equation | geometric sum: $y[n] = a y[n-1] + x[n] - a^N x[n-N]$ | 3.4 |
| a pole-zero plot and ROC | positive powers of z, cancel, causal ROC outside the outermost pole | 4.1 |
| a sketch of the magnitude | zeros give valleys, poles give peaks; use the vector lengths | 4.2 |
| the group delay from a phase or a phase delay | differentiate the unwrapped phase; $\tau_p = \tau_g$ only if $\beta = 0$ | 5.2 |
| an impulse response with constant group delay τ | length $2\tau + 1$, symmetric about τ | 6.4 |
| the type of h, or the type of $(-1)^n h[n]$ | symmetry and length; for odd M, II and IV swap; lowpass and highpass swap | 6.1, 6.3 |
| whether a type can be lowpass or highpass | forced zeros at $z = 1$ and $z = -1$ | 6.1 |
| an all-pass with a given pole, or a real one | $\frac{z^{-1} - a^{\ast}}{1 - a z^{-1}}$, then pair conjugates | 7.1, 7.2 |
| the minimum-phase filter with the same magnitude | move outside zeros c to $1/c^{\ast}$ and scale by $\vert c \vert$ | 7.4 |
| FIR or IIR for an application | constant group delay needs FIR; otherwise IIR is cheaper | 8.2 |
| the number of alternations | at least $L + 2$, at most $L + 3$, with $L = (N - 1)/2$ | 9.3 |
| a small minimax design | map to $x = \cos\omega$, alternate $\pm\delta$ at $L + 2$ points, solve, check | 9.4 |
| the FIR order or length needed for given specs | the order estimate | 9.5 |
| a Butterworth design through the bilinear transformation | translate with $\tan(\omega/2)$, solve for N and $\omega_c$, apply | 10 |
| the DFT length for filtering without wraparound | $N \ge L_x + L_h - 1$ | 11 |
| a TDFT row as a filter | $w[-n] e^{j\omega_0 n}$, with response $W(e^{j(\omega_0 - \omega)})$ | 13.1 |
| the band of a wavelet row | each lowpass step halves the band; the highpass takes its top half | 13.2 |

---

## 15. Practice problems with answers

These cover the taught-but-untested topics. Every answer was checked numerically [Derived].

1. **All-pass.** Specify a first-order all-pass filter with its pole at $z = -0.5$: its system function, zero, difference equation, and group delay at $\omega = \pi$.
   - $H(z) = \frac{z^{-1} + 0.5}{1 + 0.5z^{-1}}$, with its zero at $-2$, and $y[n] = -0.5y[n-1] + 0.5x[n] + x[n-1]$. The pole has angle π and radius 0.5, so the group delay peaks there at $\frac{1 + 0.5}{1 - 0.5} = 3$.
2. **Real all-pass.** Specify a real all-pass filter with poles at $0.5e^{\pm j\pi/3}$.
   - $\mathrm{Re}(a) = 0.25$ and $\vert a \vert^2 = 0.25$, so $H(z) = \frac{0.25 - 0.5z^{-1} + z^{-2}}{1 - 0.5z^{-1} + 0.25z^{-2}}$, with zeros at $2e^{\pm j\pi/3}$, and $y[n] = 0.5y[n-1] - 0.25y[n-2] + 0.25x[n] - 0.5x[n-1] + x[n-2]$.
3. **Removing inputs.** Find the shortest causal FIR filter with $h[0] = 1$ whose output is 0 for $x[n] = 2 + \cos(\pi n/3 + \phi)$. What type is it?
   - It needs zeros at 1 and $e^{\pm j\pi/3}$: $H(z) = (1 - z^{-1})(1 - z^{-1} + z^{-2}) = 1 - 2z^{-1} + 2z^{-2} - z^{-3}$. Then $h = [1, -2, 2, -1]$ is antisymmetric with even length, so it is Type IV with group delay 1.5. Its zero at $z = 1$ is the one every Type IV filter has.
4. **Minimax.** Design the optimal 3-point Type I lowpass with $\omega_p = \pi/3$, $\omega_s = 2\pi/3$ and $\delta_p = \delta_s$. How many alternations does it have?
   - The bands become $[0.5, 1]$ and $[-1, -0.5]$. Alternating at $-1$, $-0.5$ and 0.5 gives $P(x) = \tfrac{1}{2} + \tfrac{2}{3}x$ and $\delta = \tfrac{1}{6}$, so $h = [\tfrac{1}{3}, \tfrac{1}{2}, \tfrac{1}{3}]$. The error is $+\tfrac{1}{6}$, $-\tfrac{1}{6}$, $+\tfrac{1}{6}$ and $-\tfrac{1}{6}$ at $x = -1$, $-0.5$, 0.5 and 1: four alternations, the extraripple maximum $L + 3$.
5. **Butterworth.** Use the bilinear transformation to design a Butterworth lowpass with $1 - \delta_p = 1/\sqrt{2}$ at $\omega_p = \pi/2$ and $\delta_s = 0.5$ at $\omega_s = 2\pi/3$.
   - $(1/\omega_c)^{2N} = 1$ and $(\sqrt{3}/\omega_c)^{2N} = 3$ give $3^N = 3$, so $N = 1$ and $\omega_c = 1$. Then $H(z) = \tfrac{1}{2}(1 + z^{-1})$: the design comes out FIR. Check: $\cos(\pi/3) = 0.5$.
6. **Types and modulation.** What type is $h = [1, 2, 2, 1]$, where are its zeros, and what is $(-1)^n h[n]$?
   - Symmetric with even length: Type II. $H(z) = (1 + z^{-1})(1 + z^{-1} + z^{-2})$ has zeros at $-1$ and $e^{\pm j2\pi/3}$, a lowpass with a null at π. Then $(-1)^n h[n] = [1, -2, 2, -1]$ is a Type IV highpass whose zeros are the old ones reflected through the origin, 1 and $e^{\pm j\pi/3}$: problem 3's filter.
7. **Minimum phase.** Write $H(z) = 1 - 2z^{-1}$ as a minimum-phase filter times an all-pass filter.
   - $H_{\min}(z) = 2 - z^{-1}$ and $H_{ap}(z) = \frac{1 - 2z^{-1}}{2 - z^{-1}}$. The minimum-phase impulse response $[2, -1]$ is h reversed.
8. **Filtering with the DFT.** A 50-point signal goes through an 11-point FIR filter using DFTs. What is the smallest DFT length that gives the linear convolution, and the smallest radix-2 FFT length?
   - $N \ge 50 + 11 - 1 = 60$, and 64 for a radix-2 FFT.
9. **TDFT row.** For the 2-point window $w[n] = u[n] - u[n-2]$, find the filter that produces the row at $\omega_0 = \pi$.
   - $h[n] = w[-n] e^{j\pi n} = \delta[n] - \delta[n+1]$, with magnitude $2\left\vert \sin(\omega/2) \right\vert$: a noncausal highpass, centered at π.
10. **Order estimate.** Estimate the order of the optimal FIR filter for $\delta_p = 0.05$, $\delta_s = 0.1$, $\omega_p = 0.4\pi$ and $\omega_s = 0.5\pi$.
    - $\frac{-10\log_{10}(0.005) - 13}{2.324 \cdot 0.1\pi} = 13.7$, so 14. Read as the textbook's order M, that is a length of 15.

---

## 16. Traps

1. **The sign convention.** The sheet's recursive equation has $+\sum a_k y[n-k]$, so its denominator is $1 - \sum a_k z^{-k}$. The textbook and the PSM model use the opposite sign [Sheet; main note, Section 6].
2. **Frequencies above π.** Reduce input frequencies mod $2\pi$ first [PS01 2.62, PS02 2.41]. A sinc with its cutoff above π is a lowpass plus an impulse; MT1 2D's official answer of 0 is wrong [main note, Section 6].
3. **The ROC behind an eigenfunction answer.** MT2 1C's $1.5(-1)^n$ needs the unit circle in the ROC, which means $\vert z \vert \lt \sqrt{3}$: an anticausal system. The causal version is unstable and has no frequency response [main note, Section 6].
4. **Complex h.** The cosine shortcut needs a real $h[n]$; otherwise evaluate H at $+\omega_0$ and at $-\omega_0$ separately [PS01 2.62].
5. **Phase jumps.** A symmetric filter's phase is $-\alpha\omega$ only where its amplitude is positive; add π where the amplitude is negative. The group delay is unaffected [PS04 2.55c, L8].
6. **Phase delay versus group delay.** They agree only when the phase line passes through the origin [L7, MT2 1D].
7. **Length, order and L.** The sheet's N is the length, $M = N - 1$ is the order, and Type I's $L = M/2$ is the order of $P(x)$. The order estimate's N is called an order on the slide and in the textbook, though Lecture 13 introduces it as the length [Sheet, L13, FIR deck].
8. **PS05 5.58.** The official solution allows a Type I or a Type IV lowpass for a symmetric highpass. But a Type IV filter has a forced zero at $\omega = 0$, so it cannot be lowpass, and modulating it gives a Type II filter, whose forced zero at π rules out highpass. Only Type I works [Text 5.7.3].
9. **The Butterworth numerator.** The IIR deck writes $(-\omega_c)^N$, which makes the DC gain $-1$ for odd N. Use $\omega_c^N$ for unit DC gain; the magnitude design is unaffected [IIR deck].
10. **Recursive FIR cost.** The 2-multiplication form relies on exact pole-zero cancellation [MT2 1B]. Coefficients equal to 0, 1 or −1 cost nothing [L5].
11. **PS05 5.28's pair.** The zero at $-1.1765$ and the pole at $-0.85$ are an all-pass factor times $1/0.85$, so they are flat at every frequency, not only near π [Derived].
12. **Real versus complex multiplications.** The sheet's FFT count, $2N\log_2 N$, is in real multiplications; the lectures count complex ones, $(N/2)\log_2 N$ [Sheet; main note, Section 2.5].

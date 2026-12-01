# Appendix: How it works

This appendix describes how a spatial light modulator (SLM) loaded with a computer-generated hologram (CGH) decomposes an incoming optical field into different spatial modes, enabling spatial-mode demultiplexing (SPADE) [1].
The derivation follows Refs.&nbsp;[2] and [3], while Refs.&nbsp;[4]-[6] provide the experimental background.

## Spatial light modulation

A phase-only SLM imposes the phase pattern $\mathcal G(x,y)$ on the incoming optical field $U(x,y)$. The transfer function is [2], [3]

$$
h(x,y)=\exp[j\mathcal G(x,y)],
$$

where $j$ is the imaginary unit. The modulated field is

$$
U'(x,y)=U(x,y)h(x,y).
$$

An ideal phase-only SLM does not change the amplitude. Instead, the amplitude is encoded in the first-order diffracted light, which is separated from the other orders by a spatial carrier frequency.

<p align="center">
  <img src="../img/cgh-spade/slm-and-holograms.webp" alt="Examples of computer-generated holograms and a phase-only SLM." style="width: 92%; max-width: 100%;">
</p>

*Figure&nbsp;1. Left: examples of computer-generated holograms for four Hermite-Gaussian modes and the corresponding intensity patterns. The gray level represents the phase pattern. Right: a phase-only SLM. The hologram examples are from Ref.&nbsp;[3]; the SLM photograph is from HOLOEYE.*

## Generating a prescribed complex field

We first consider the second encoding method in Ref.&nbsp;[2], which we call the Arrizón 2 algorithm. The method was introduced to generate a prescribed complex field under uniform illumination, $U(x,y)=1$. With a different optical arrangement, the same CGH can also be used for mode decomposition [4].

Suppose that we intend to realize a complex amplitude modulation whose polar form is

$$
V(x,y)=a(x,y)\exp[j\varphi(x,y)],
$$

where the amplitude $a$ lies in $[0,1]$ and the phase $\varphi$ lies in $[-\pi,\pi]$. At a fixed amplitude, we expand the transfer function in Eq.&nbsp;(1) as a Fourier series in $\varphi$,

$$
h(x,y)=\sum_{q=-\infty}^{\infty}c_q^a\exp(jq\varphi),
$$

where, writing the displayed phase as $\psi(\varphi,a)$,

$$
c_q^a=\frac{1}{2\pi}\int_{-\pi}^{\pi}
\exp[j\psi(\varphi,a)]\exp(-jq\varphi)\dd{\varphi}.
$$

Consider the first-order term, $q=1$. Integration over $\varphi$ leaves $c_1^a$ as a function of $a$ alone. If

$$
c_1^a=\kappa a,
$$

where $\kappa$ is a positive constant, the first-order term becomes $\kappa a\exp(j\varphi)$, proportional to the desired field. Equating the real and imaginary parts of Eq.&nbsp;(5) gives

$$
\begin{aligned}
\int_{-\pi}^{\pi}\sin\qty(\mathcal G-\varphi)\dd{\varphi} &=0,\\
\int_{-\pi}^{\pi}\cos\qty(\mathcal G-\varphi)\dd{\varphi} &=2\pi\kappa a .
\end{aligned}
$$

The second integral is at most $2\pi$. Since the target amplitude can reach unity, $\kappa\leq1$. This bound limits the diffraction efficiency of the hologram.

The Arrizón 2 algorithm uses the CGH

$$
\mathcal G(x,y)=f(a)\sin\varphi,
$$

where $f(\cdot)$ is a nonlinear mapping to be determined. For $U(x,y)=1$, it follows from the Jacobi-Anger identity [2] that the outgoing field is

$$
U'(x,y)=\exp[jf(a)\sin\varphi]
=\sum_{m=-\infty}^{\infty}J_m[f(a)]\exp(jm\varphi),
$$

where $J_m$ is the $m$th-order Bessel function of the first kind. Comparing Eq.&nbsp;(4) and Eq.&nbsp;(9) gives $c_q^a=J_q[f(a)]$. For the first-order term,

$$
c_1^a=J_1[f(a)]=\kappa a.
$$

The function $f(a)$ is obtained by numerically inverting Eq.&nbsp;(10). The constant factor $\kappa$ is limited by the maximum of $J_1$, which is approximately $0.5819$. With this choice of $f(\cdot)$, the CGH satisfies Eq.&nbsp;(7).

The desired field is generated at the SLM plane and can be relayed to another plane with a $4f$ imaging system [7]. The diffraction orders overlap at the SLM, so we use a spatial carrier frequency to isolate the first-order diffracted light. We describe the carrier in a later section.

<p align="center">
  <img src="../img/cgh-spade/bessel-and-fa.svg" alt="Bessel functions and the function f(a)." style="width: 82%; max-width: 100%;">
</p>

*Figure&nbsp;2. Left: Bessel functions of the first kind, $J_0(x)$ and $J_1(x)$. Right: the function $f(a)$ obtained by numerically inverting Eq.&nbsp;(10) with $\kappa=0.5819$.*

## Mode decomposition

The CGH in Eq.&nbsp;(8) was designed to generate a prescribed field. With a Fourier lens, the same CGH can also decompose an incoming optical field. A Fourier lens with focal length $f$ performs the transform from its front focal plane to its back focal plane [7].

Suppose that the incoming field $U(x,y)$ is expanded in an orthonormal set of transverse spatial modes $\{\phi_n(x,y)\}$,

$$
U(x,y)=\sum_{n=1}^{\infty}c_n\phi_n(x,y).
$$

The modes satisfy

$$
\ip{\phi_n}{\phi_m}
=\iint\phi_n^*(x,y)\phi_m(x,y)\dd{x}\dd{y}
=\delta_{nm},
$$

where $\delta_{nm}$ is the Kronecker delta. The expansion coefficients are

$$
c_n=\ip{\phi_n}{U}
=\iint\phi_n^*(x,y)U(x,y)\dd{x}\dd{y}.
$$

In the first-order diffracted light, the CGH modulates $U(x,y)$ as

$$
U'_1(x,y)=\kappa a(x,y)\exp[j\varphi(x,y)]U(x,y).
$$

Let $(F_X,F_Y)$ denote the coordinates in the Fourier plane, and let $k_0=2\pi/\lambda$. The field in that plane is [7]

$$
W(F_X,F_Y)=A_0\iint U'_1(x,y)
\exp\qty[-j\frac{k_0}{f}(xF_X+yF_Y)]\dd{x}\dd{y},
$$

where $A_0$ is a constant. We choose $a\exp(j\varphi)$ proportional to $\phi_n^*$. At the center of the Fourier plane, $F_X=F_Y=0$, the exponential in Eq.&nbsp;(15) equals unity. The intensity is then

$$
I(0,0)=\abs{W(0,0)}^2
\propto\abs{\iint\phi_n^*(x,y)U(x,y)\dd{x}\dd{y}}^2
=\abs{c_n}^2 .
$$

Thus the intensity at this point is proportional to $\abs{c_n}^2$, the squared magnitude of the expansion coefficient. This is the mode decomposition used in SPADE [4], [1].

<p align="center">
  <img src="../img/cgh-spade/mode-decomposition.webp" alt="Mode decomposition with an SLM." style="width: 60%; max-width: 100%;">
</p>

*Figure&nbsp;3. Mode decomposition with an SLM. The incoming field is expanded in a set of transverse spatial modes; the first-order diffracted light from the CGH is proportional to the conjugate of the selected mode, and a Fourier lens maps the overlap onto the Fourier plane. The figure uses $\Psi_n$ for the mode basis; the text uses $\phi_n$. Adapted from Ref.&nbsp;[3].*

## Spatial carrier frequency

To isolate the first-order term, we add spatial carrier frequencies $u_0$ and $v_0$ to the CGH:

$$
\mathcal G'(x,y)=f(a)\sin\qty[\varphi+2\pi(u_0x+v_0y)].
$$

The corresponding transfer function is

$$
h'(x,y)=\sum_{q=-\infty}^{\infty}J_q[f(a)]
\exp(jq\varphi)\exp[j2\pi q(u_0x+v_0y)].
$$

For each order $q$, the carrier adds a linear phase factor. By the Fourier shift theorem [7], the field of order $q$ is shifted in the Fourier plane by an amount proportional to $qu_0$ and $qv_0$. Choosing $u_0$ and $v_0$ large enough separates the first-order term from the other orders; an aperture then transmits the first order and blocks the rest. The encoded field is obtained at the cost of some optical power.

It is convenient to write the carrier frequencies as $u_0=n_x/L_x$ and $v_0=n_y/L_y$, where $n_x$ and $n_y$ are the numbers of phase cycles across the grid.

## Generating the hologram for the plus and minus modes

Our experiment used PM-SPADE, which projects the incoming optical field onto the plus and minus modes. For a displacement along $y$, these modes are superpositions of the two lowest-order Hermite-Gaussian (HG) modes [5], [6]:

$$
\phi_\pm(x,y)=\frac{\phi_{00}(x,y)\pm\phi_{01}(x,y)}{\sqrt{2}}.
$$

The two lowest-order HG modes are

$$
\phi_{00}(x,y)=\frac{1}{\sqrt{2\pi}\sigma}
\exp\qty(-\frac{x^2+y^2}{4\sigma^2}),
$$

$$
\phi_{01}(x,y)=\frac{1}{\sqrt{2\pi}\sigma}\frac{y}{\sigma}
\exp\qty(-\frac{x^2+y^2}{4\sigma^2}).
$$

Thus

$$
\phi_\pm(x,y)=\frac{1}{2\sqrt{\pi}\sigma}
\qty(1\pm\frac{y}{\sigma})
\exp\qty(-\frac{x^2+y^2}{4\sigma^2}).
$$

The mode functions take both positive and negative values; a negative value corresponds to a phase factor of $\exp(j\pi)$. The amplitude and phase are therefore

$$
a_\pm(x,y)=\abs{\phi_\pm(x,y)},\qquad
\varphi_\pm(x,y)=\arg[\phi_\pm(x,y)],
$$

where $\arg$ denotes the argument of a complex number. Substituting these into Eq.&nbsp;(17) gives the CGH for the selected PM mode.

Because the HG modes are real, $\phi_\pm=\phi_\pm^*$, so the CGH for either projection can be calculated directly from Eq.&nbsp;(22). In the experiment, a common horizontal carrier isolates the first-order term, while opposite vertical carriers place the two PM modes at different positions in the Fourier plane. Both projections are then read out in a single exposure [5], [6].

## Summary

The CGH encodes the amplitude and phase of a target mode in the first-order diffracted light. The spatial carrier separates this order from the others, and a Fourier lens converts the encoded mode into a measurement of the overlap with the incoming field. The PM basis in Eq.&nbsp;(19) is the one used in the experiment; the same procedure applies to other mode pairs.

The phase pattern is mapped to 8-bit grayscale values for display and saving. The phase modulation of a physical SLM depends on its grayscale-to-phase response at the operating wavelength, so this response should be calibrated before the CGH is used in an experiment.

## References

1. M. Tsang, R. Nair, X.-M. Lu, Quantum theory of superresolution for two incoherent optical point sources, Physical Review X 6 (3) (2016) 031033. [doi:10.1103/physrevx.6.031033](https://doi.org/10.1103/physrevx.6.031033).
2. V. Arrizón, U. Ruiz, R. Carrada, L. A. González, Pixelated phase computer holograms for the accurate encoding of scalar complex fields, Journal of the Optical Society of America A 24 (11) (2007) 3500. [doi:10.1364/josaa.24.003500](https://doi.org/10.1364/josaa.24.003500).
3. C. Rosales-Guzmán, A. Forbes, How to Shape Light with Spatial Light Modulators, SPIE Press, Bellingham, 2017. [doi:10.1117/3.2281295](https://doi.org/10.1117/3.2281295).
4. M. Paúr, B. Stoklasa, Z. Hradil, L. L. Sánchez-Soto, J. Rehacek, Achieving the ultimate optical resolution, Optica 3 (10) (2016) 1144. [doi:10.1364/optica.3.001144](https://doi.org/10.1364/optica.3.001144).
5. C. Zhou, J. Xin, Y. Li, X.-M. Lu, Measuring small displacements of an optical point source with digital holography, Optics Express 31 (12) (2023) 19336. [doi:10.1364/oe.486539](https://doi.org/10.1364/oe.486539).
6. C.-N. Hu, J. Xin, X.-M. Lu, Measuring the oscillation frequency beyond the diffraction limit, Physical Review Letters 135 (2025) 243802. [doi:10.1103/szcc-vk9r](https://doi.org/10.1103/szcc-vk9r).
7. J. W. Goodman, Introduction to Fourier Optics, 4th Edition, W. H. Freeman, New York, 2017.

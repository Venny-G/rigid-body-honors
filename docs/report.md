# Shape and rotational stability

Venkataashish Gogineni. PHY 221, General Physics I. December 8, 2026.

[Download the formatted report](Physics_Honors_Report.pdf).

Shape and rotational stability

Stability of Torque-Free Rigid-Body Rotation: The Intermediate-Axis Theorem

Venkataashish GogineniPHY 221, General Physics IHonors project report, December 8, 2026

## Purpose and course extension

How does changing a cube into a block with three unequal side lengths change the stability of its rotation? This investigation extends fixed-axis rotational mechanics to motion with three angular-velocity components. It connects conservation of angular momentum, moments of inertia, coupled differential equations, and numerical simulation.

The model follows a uniform rigid block with its center of mass fixed at the origin and no external torque. The laboratory axes remain fixed. Body axes 1, 2, and 3 rotate with the block and lie along its full side lengths a, b, and c. These are principal axes, so the body-frame angular momentum components satisfy Lᵢ = Iᵢωᵢ. The dimensions are illustrative model inputs, rather than measurements of a physical experiment.

## A controlled progression in shape

| Geometry | Full sides a, b, c (m) | I₁, I₂, I₃ (kg m²) |

| --- | --- | --- |

| Cube | 1.0, 1.0, 1.0 | 0.166667, 0.166667, 0.166667 |

| Stretched | 1.2, 1.0, 1.0 | 0.166667, 0.203333, 0.203333 |

| Asymmetric | 1.2, 1.0, 0.8 | 0.136667, 0.173333, 0.203333 |

Mass is 1.0 kg in every case. Keeping mass constant while changing volume changes density. All runs use the same initial angular speed of 4.0 rad/s and the same 0.25° tilt away from the selected axis. Their initial kinetic energies therefore differ.

| Selected initial axis | Initial (ω₁, ω₂, ω₃), rad/s |

| --- | --- |

| 1 | (3.999962, +0.012341, −0.012341) |

| 2 | (+0.012341, 3.999962, −0.012341) |

| 3 | (+0.012341, −0.012341, 3.999962) |

The selected component is 4 cos(0.25°). The two other components have magnitude 4 sin(0.25°)/√2 and opposite signs. The same three initial vectors are used for all geometries, giving nine runs.

## Equations and numerical method

For a uniform rectangular block, integrating squared distance from each principal axis gives the following moments. Each moment depends on the two dimensions perpendicular to that axis.

$$

I_1=\frac{M}{12}(b^2+c^2),\quad I_2=\frac{M}{12}(a^2+c^2),\quad I_3=\frac{M}{12}(a^2+b^2)

$$

Zero external torque means that the angular momentum vector is constant in the laboratory. In a rotating body frame, the transport relation adds the change caused by the rotating axes. Applying that relation and substituting Lᵢ = Iᵢωᵢ gives Euler’s equations. [1]

$$

\underbrace{\left(\frac{d\mathbf L}{dt}\right)_{\!\rm lab}}_{\boldsymbol\tau=0}=\left(\frac{d\mathbf L}{dt}\right)_{\!\rm body}+\boldsymbol\omega\times\mathbf L

$$

$$

\begin{aligned}\dot\omega_1&=\frac{I_2-I_3}{I_1}\omega_2\omega_3,\\\dot\omega_2&=\frac{I_3-I_1}{I_2}\omega_3\omega_1,\\\dot\omega_3&=\frac{I_1-I_2}{I_3}\omega_1\omega_2.\end{aligned}

$$

The simulation evaluates all three derivatives together from the current angular velocity. It integrates the full nonlinear equations for 40 s using SciPy’s adaptive DOP853 solver with relative tolerance 10⁻¹⁰ and absolute tolerance 10⁻¹². The 2,001 requested output times are separated by 0.02 s. They are sampling times, rather than fixed integration steps. [2]

A scalar-first unit quaternion q records orientation and maps body vectors into laboratory coordinates. The initial body and laboratory axes coincide. The orientation calculation uses the body-frame angular velocity already obtained from Euler’s equations. [3]

$$

\dot q=\frac12q\otimes(0,\boldsymbol\omega),\qquad q(0)=(1,0,0,0)

$$

A quaternion stores an orientation using four numbers. It enables the animation to rotate the block and compute where its marked axes point. The stability prediction itself comes from the three angular-velocity equations above. The HTML display plays precomputed simulation data and does not solve a separate physical model.

## What changes as symmetry is removed

For the cube, all three moment differences vanish, so all three body-frame angular-velocity components remain constant. The object still rotates in the laboratory. Constant components describe a steady spin vector relative to the body.

For the stretched block, I₂ = I₃ = J. Consequently, ω₁ remains constant and the other components satisfy ω̇₂ = kω₃ and ω̇₃ = −kω₂, where k = (J − I₁)ω₁(0)/J. Their combined squared magnitude remains constant. Near an axis in the equal-moment plane, a small ω₁ produces slow motion within that plane. There is no uniquely intermediate moment in this geometry.

![Simulation comparison](figures/geometry_comparison.png)

Figure 1. Full nonlinear solutions for all nine runs. Each row changes the shape and each column changes the initial spin axis. Blue, orange, and green show ω₁, ω₂, and ω₃, divided by the common initial speed. Data and plots are generated by the accompanying notebook.

For the asymmetric block, I₁ < I₂ < I₃. Spins near axes 1 and 3 show small oscillations. Near axis 2, the transverse components become large while ω₂ reverses sign during repeated transitions. Conservation laws constrain the motion. The components cannot grow exponentially without limit.

## Why the intermediate axis is unstable

Near an axis-2 spin, set ω₁ = x, ω₂ = Ω + y, and ω₃ = z, where Ω = ω₂(0). Neglecting products of small disturbances gives ẏ = 0 to first order and the transverse equations below.

$$

\dot x=Az,\quad\dot z=Bx,\quad A=\frac{I_2-I_3}{I_1}\Omega,\quad B=\frac{I_1-I_2}{I_3}\Omega

$$

Differentiating the first equation and substituting the second gives ẍ = ABx. For I₁ < I₂ < I₃, both A and B are negative, so AB is positive. Define its positive square root as the growth rate λ.

$$

\ddot x=\lambda^2x,\quad\lambda=|\Omega|\sqrt{\frac{(I_3-I_2)(I_2-I_1)}{I_1I_3}}

$$

$$

x(t)=C_+e^{\lambda t}+C_-e^{-\lambda t},\qquad C_\pm=\frac12\left(x_0\pm\frac{Az_0}{\lambda}\right)

$$

The initial conditions determine the growing and decaying modes. Both transverse components participate because ż = Bx. Near axes 1 and 3, the corresponding product is negative, giving bounded oscillations in the linear model.

| Initial axis | Linear prediction | Rate for this block |

| --- | --- | --- |

| 1 | Bounded oscillations | ν₁ = 1.053418 s⁻¹ |

| 2 | Growing and decaying modes | λ = 0.795823 s⁻¹ |

| 3 | Bounded oscillations | ν₃ = 1.162247 s⁻¹ |

Moment ratios are dimensionless, so each rate has units of inverse seconds. For the intermediate spin, the e-folding time 1/λ ≈ 1.257 s describes amplitude growth.

![Simulation comparison](figures/linear_prediction.png)

Figure 2. Solid curves show the full simulation and dashed curves the linear prediction. The intermediate-axis panel ends when transverse spin reaches 15% of the initial speed. The stable-axis panels span 40 s.

## Agreement, reliability, and limitations

Over the displayed early intermediate-axis interval, the largest relative transverse-vector discrepancy is 0.5545%. The first sampled discrepancy above 1% occurs at 4.840 s. These percentages compare the linear approximation with the full nonlinear model, using the following measure. The 15% plotting cutoff and 1% discrepancy threshold are analysis choices.

$$

\epsilon(t)=\frac{\|\boldsymbol\omega_{\perp,\rm linear}(t)-\boldsymbol\omega_{\perp,\rm full}(t)\|}{\|\boldsymbol\omega_{\perp,\rm full}(t)\|}

$$

Later disagreement is expected. Once the transverse components grow, their products change the main-spin component and Ω can no longer be treated as constant. The nonlinear simulation continues to conserve energy and laboratory angular momentum. That disagreement has a different origin from the much smaller numerical integration error.

$$

E=\frac12\sum_{i=1}^3 I_i\omega_i^2,\qquad\mathbf L_{\rm lab}=R(q)\,\begin{pmatrix}I_1\omega_1\\I_2\omega_2\\I_3\omega_3\end{pmatrix}

$$

| Check | Largest observed change |

| --- | --- |

| Relative energy drift, all nine runs | 5.74 × 10⁻¹² |

| Relative laboratory angular-momentum vector drift | 1.91 × 10⁻¹⁰ |

| Absolute unit-quaternion norm drift | 4.63 × 10⁻¹⁰ |

| Axis-2 refinement difference / initial speed | 1.33 × 10⁻¹¹ |

| Cube maximum angular-velocity component change | 0.00 rad/s |

| Stretched maximum ω₁ change | 0.00 rad/s |

Drifts are maxima over the stored output samples. Relative angular-momentum drift uses the norm of the vector change divided by the initial magnitude. The refinement check compares the asymmetric axis-2 run with tolerances tightened to 10⁻¹² and 10⁻¹⁴. SciPy normalizes the quaternions when converting them to rotations. The quaternion diagnostic uses the raw integrated values before this normalization.

The study verifies consistency within an ideal torque-free model. It does not validate the model against an experiment, include drag or deformation, or establish chaotic dynamics. Exponential departure from an unstable principal-axis spin is the supported conclusion. A future extension would vary the third side continuously, measure early growth, and compare it with the predicted λ as two moments approach equality.

Development note. AI assistance was used in developing the notebook, explaining the mathematics, and drafting this report.

## References

1. J. Peraire and S. Widnall. [Lecture L28: 3D Rigid Body Dynamics, Equations of Motion, Euler’s Equations](https://ocw.mit.edu/courses/16-07-dynamics-fall-2009/5e1d8699338146e5127080b880b906d6_MIT16_07F09_Lec28.pdf). MIT OpenCourseWare, 2009.
2. SciPy developers. [solve_ivp documentation](https://docs.scipy.org/doc/scipy/reference/generated/scipy.integrate.solve_ivp.html). DOP853 and tolerance descriptions.
3. Joan Solà. [Quaternion Kinematics for the Error-State Kalman Filter](https://arxiv.org/abs/1711.02508). 2017. Body-frame angular-velocity convention.

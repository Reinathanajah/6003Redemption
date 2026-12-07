<p align="center">
  <img src="assets/mit_6003_course.jpg" alt="MIT 6.003 Signals and Systems" height="86" valign="middle" />
  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/mit_ocw_logo_dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="assets/mit_ocw_logo_light.png" />
    <img src="assets/mit_ocw_logo_light.png" alt="MIT OpenCourseWare" height="52" valign="middle" />
  </picture>
</p>

<h1 align="center">6003Redemption: ASTRAL-1 Industrial Case-Study Series</h1>

<p align="center">
  An end-to-end, three-problem recreational engineering series modeled on real orbital optical inter-satellite link hardware, grounded strictly in <a href="https://ocw.mit.edu/courses/6-003-signals-and-systems-fall-2011/">MIT 6.003 Signals and Systems (Fall 2011)</a> Lectures 1 through 16 plus DFT/FFT spectral parameter evaluation.
</p>

---

### Problem Set Document

* **[MIT6003_ASTRAL1_Case_Studies.pdf](MIT6003_ASTRAL1_Case_Studies.pdf)**: Complete 11-page problem set with textbook-style electromechanical and CMOS circuit schematics, verified physical component parameters, and analytical self-verification checkpoint tables.

### Unified Signal Chain (ASTRAL-1 OISL Terminal)

| Problem | Subsystem | Core MIT 6.003 Topics | Physical Coupling |
| :--- | :--- | :--- | :--- |
| **Problem 1** | Spacecraft Bus Attitude & Reaction-Wheel Desaturation | Operators $\mathcal{A}$ and $\mathcal{R}$, Forward vs. Hybrid Backward/Forward Euler, $Z$-transform multi-ROC classification, discrete-time convolution, two-tap Deadbeat vs. Critically Damped control, $H(e^{j\Omega})$ structural attenuation | Residual thruster pulse propagates into the optical bench |
| **Problem 2** | Fine-Steering Mirror (FSM) Electro-Mechanical Servo | Laplace $H_m(s)$, continuous-time convolution peak, Black's equation with 3-4-5 PD pole placement, Bode compliance peaking, CTFT Parseval energy bound, 3rd-order RL coil root-locus instability, Stirling cryocooler CTFS (differentiation) and CTFT single-cycle bridge | Sub-microradian stabilized beam plus residual cryocooler sideband illuminates the receiver photodiode |
| **Problem 3** | Coherent CMOS Miller TIA & Non-Causal Digital Equalizer | Exact two-node KCL with RHP zero, minimum-phase and all-pass factorization, step inverse undershoot, shunt-feedback root locus and resonant Bode peaking, triangular sync-burst double-differentiation CTFS, CTFT convolution bridge, Parseval power fraction, baseband FFT bin/window sizing, Trapezoidal (Bilinear) discretization, two-sided BIBO-stable equalizer ROC | Recovers optical data and monitors cryocooler/wheel telemetry sidebands |

### Syllabus Boundary

All derivations and analytical checkpoints stay strictly within **MIT 6.003 Fall 2011 Lectures 1 to 16** (continuous- and discrete-time LTI systems, feedback, $Z$/Laplace transforms, discrete approximations, convolution, frequency response, Bode plots, root locus, CTFS, CTFT, and Parseval's relations) together with **DFT/FFT parameter evaluation** (frequency resolution, window length, bin indexing, and radix-2 operation counts). Lecture 21+ sampling-aliasing, quantization, and modulation topics are intentionally excluded.

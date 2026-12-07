<p align="center">
  <img src="assets/mit_6003_course.jpg" alt="MIT 6.003 Signals and Systems" height="86" valign="middle" />
  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/mit_ocw_logo_dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="assets/mit_ocw_logo_light.png" />
    <img src="assets/mit_ocw_logo_light.png" alt="MIT OpenCourseWare" height="52" valign="middle" />
  </picture>
</p>

<h1 align="center">MIT 6.003 Signals and Systems: Industrial Case Studies</h1>

<p align="center">
  Three coupled industrial engineering case studies on an orbital optical inter-satellite link terminal, built around <a href="https://ocw.mit.edu/courses/6-003-signals-and-systems-fall-2011/">MIT 6.003 Signals and Systems (Fall 2011)</a> Lectures 1 through 16 and DFT/FFT spectral parameter evaluation.
</p>

---

### Problem Set

* **[MIT6003_Industrial_Case_Studies.pdf](MIT6003_Industrial_Case_Studies.pdf)**: Complete 14-page problem set with monochrome textbook schematics, exact physical component parameters, and verified analytical checkpoint tables.

### Coupled Subsystems

| Problem | Subsystem | Core Topics |
| :--- | :--- | :--- |
| **Problem 1** | Bus Attitude & Reaction-Wheel Desaturation | Operators $\mathcal{A}$ and $\mathcal{R}$, Forward vs. Hybrid Backward/Forward Euler, $Z$-transform multi-ROC classification, discrete-time convolution, two-tap Deadbeat vs. Critically Damped control, $H(e^{j\Omega})$ structural attenuation |
| **Problem 2** | Fine-Steering Mirror Servo & Cryocooler Jitter | Laplace $H_m(s)$, continuous-time convolution, Black's equation with 3-4-5 PD pole placement, Bode compliance peaking, CTFT Parseval energy bound, 3rd-order RL coil root-locus instability, Stirling cryocooler CTFS and CTFT bridge |
| **Problem 3** | Coherent CMOS Miller TIA & Non-Causal Equalizer | Exact two-node KCL with RHP zero, minimum-phase and all-pass factorization, step inverse undershoot, shunt-feedback root locus and resonant Bode peaking, triangular sync-burst CTFS/CTFT/Parseval, baseband FFT bin/window sizing, Bilinear discretization, two-sided BIBO-stable equalizer ROC |

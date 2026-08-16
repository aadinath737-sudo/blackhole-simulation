# Relativistic Black Hole Ray Marcher (WebGL / GLSL)

An interactive, real-time 3D visualizer that simulates gravitational light bending (lensing) around a Schwarzschild black hole using GPU-accelerated **4th-Order Runge-Kutta (RK4)** numerical integration.

---

##  Live Demo

[**Click Here to Experience the Interactive Simulation**](https://YOUR-GITHUB-USERNAME.github.io/YOUR-REPOSITORY-NAME/)

---

## 🌌 Overview & Physics Implementation

In General Relativity, mass curves spacetime. Light rays passing near a black hole do not travel in straight lines; instead, their paths bend along geodesics in the Schwarzschild metric.

This project implements a **curved-space ray marcher** directly in a WebGL fragment shader. For every pixel on screen, a photon ray is back-traced into space. As it passes the black hole, its trajectory bends based on the relativistic acceleration equation:

$$\vec{a} = -\frac{3 R_s}{2 r^5} (\vec{r} \times \vec{v})^2 \vec{r}$$

### Key Physical Effects Simulated:
- **Photon Sphere & Event Horizon ($r = 1.5 R_s$ & $r = R_s$):** Rays crossing $r \le R_s$ are captured, rendering the signature pitch-black shadow.
- **Relativistic Doppler Beaming:** Gas in the accretion disk orbiting *toward* the camera is Doppler-shifted (blueshifted) and brightened, while gas moving *away* is redshifted and dimmed.
- **Gravitational Redshift:** Light escaping from deep within the gravitational potential well loses energy, shifting its wavelength toward longer/redder spectral bands.
- **Accretion Disk Turbulence:** Procedural 2D Simplex noise simulates realistic plasma turbulence orbiting with Keplerian velocities ($\omega \propto r^{-1.5}$).

---

## Technical & Numerical Engineering

To run real-time at **60 FPS in a web browser**, the simulation balances numerical precision with GPU performance:

| Technique | Implementation Details |
| :--- | :--- |
| **Numerical Integration** | Upgraded from basic Euler integration to **4th-Order Runge-Kutta (RK4)**. RK4 evaluates 4 sub-steps ($k_1, k_2, k_3, k_4$) per ray step, eliminating artificial energy drift near the photon sphere. |
| **Adaptive Step Sizing** | Dynamic integration step size scales with radial distance ($\Delta s \propto r$). This preserves sub-pixel accuracy close to the horizon while maximizing speed in flat spacetime. |
| **GPU Parallelism** | Entire ray marching loop, noise evaluation, and camera transformations run concurrently across GPU threads using customized **GLSL fragment shaders**. |

---

## 🎮 Features & Interactivity

- **360° Free Camera Orbit:** Smooth click-and-drag controls to orbit around the black hole's accretion disk plane.
- **Dynamic Zoom:** Mouse wheel distance scaling from deep space ($20 R_s$) to the photon sphere edge ($3 R_s$).
- **Live Physics Controls (`lil-gui`):** Real-time adjustment of parameters:
  - Schwarzschild Horizon Radius ($R_s$)
  - Accretion Disk Orbital Velocity
  - Doppler Beaming Intensity Factor

---

## 💻 Tech Stack

- **Graphics & Shaders:** WebGL 1.0, GLSL (OpenGL Shading Language)
- **Frontend Stack:** HTML5, JavaScript (ES6+), CSS3
- **Libraries:** `lil-gui` (UI Controls)

---

## 📁 How to Run Locally

1. Clone this repository:
   ```bash
   git clone [https://github.com/YOUR-GITHUB-USERNAME/YOUR-REPOSITORY-NAME.git](https://github.com/YOUR-GITHUB-USERNAME/YOUR-REPOSITORY-NAME.git)

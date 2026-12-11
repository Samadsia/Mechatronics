# 3-DOF coupled mass-spring system (Lagrangian Formulation)

Analytical derivation and **20-sim** equation-based simulation of a 3-degree-of-freedom vertical mass-spring network. This model serves as the mathematical ground truth for validating equivalent multi-body **Bond Graph** models in later modules.

---

## Physical system & coordinates

* **Degrees of Freedom ($n = 3$):** Vertical displacements $x_1, x_2, x_3$ of masses $m_1, m_2, m_3$ ($N = 3$ masses, $N_c = 2$ planar/lateral constraints per mass).
* **Assumptions:** Gravity neglected ($g = 0\text{ m/s}^2$) and undamped baseline ($b_1 = b_2 = b_3 = 0\text{ N}\cdot\text{s/m}$).

---

## Lagrangian equations of motion

### Energy Formulations
* **Kinetic Energy ($T$):**
  $$T = \frac{1}{2}\left(m_1 \dot{x}_1^2 + m_2 \dot{x}_2^2 + m_3 \dot{x}_3^2\right)
* **Potential Energy ($V$):**
  V = \frac{1}{2}\left(k_1 x_1^2 + k_2 x_2^2 + k_3 x_3^2 + k_4(x_2 - x_3)^2 + k_5(x_1 - x_3)^2 + k_6(x_1 - x_2)^2\right)
* **Lagrangian ($L = T - V$):** Applying \frac{d}{dt}\left(\frac{\partial L}{\partial \dot{x}_i}\right) - \frac{\partial L}{\partial x_i} = 0 yields the coupled matrix ODE:
  \begin{bmatrix} m_1 & 0 & 0 \\ 0 & m_2 & 0 \\ 0 & 0 & m_3 \end{bmatrix} \begin{Bmatrix} \ddot{x}_1 \\ \ddot{x}_2 \\ \ddot{x}_3 \end{Bmatrix} + \begin{bmatrix} k_1 + k_5 + k_6 & -k_6 & -k_5 \\ -k_6 & k_2 + k_4 + k_6 & -k_4 \\ -k_5 & -k_4 & k_3 + k_4 + k_5 \end{bmatrix} \begin{Bmatrix} x_1 \\ x_2 \\ x_3 \end{Bmatrix} = \begin{Bmatrix} 0 \\ 0 \\ 0 \end{Bmatrix}

---

## Simulation parameters

| Parameter | Symbol | Value | Unit | Description |
| :--- | :---: | :---: | :---: | :--- |
| Mass 1 | $m_1$ | `15.0` | $\text{kg}$ | Upper mass |
| Mass 2 | $m_2$ | `30.0` | $\text{kg}$ | Middle mass |
| Mass 3 | $m_3$ | `15.0` | $\text{kg}$ | Lower mass |
| Spring 1 | $k_1$ | `50.0` | $\text{N/m}$ | Top ground spring ($m_1$) |
| Spring 2 | $k_2$ | `100.0` | $\text{N/m}$ | Middle ground spring ($m_2$) |
| Spring 3 | $k_3$ | `50.0` | $\text{N/m}$ | Bottom ground spring ($m_3$) |
| Spring 4 | $k_4$ | `20.0` | $\text{N/m}$ | Coupling spring ($m_2 \leftrightarrow m_3$) |
| Spring 5 | $k_5$ | `70.0` | $\text{N/m}$ | Coupling spring ($m_1 \leftrightarrow m_3$) |
| Spring 6 | $k_6$ | `10.0` | $\text{N/m}$ | Coupling spring ($m_1 \leftrightarrow m_2$) |
| Initial Velocity 2 | $\dot{x}_2(0)$ | `0.2` | $\text{m/s}$ | Initial impulse on $m_2$ (all other ICs = $0$) |

---

## simulation results & verification

* **Energy Conservation:** Total mechanical energy remains constant at $E_{\text{total}} = T + V = \frac{1}{2}(30)(0.2)^2 = 0.6\text{ J}$ throughout the $10\text{ s}$ run, confirming zero numerical drift.
* **Modal Coupling:** Because $m_1$ and $m_3$ have identical masses and ground stiffnesses with strong coupling ($k_5 = 70\text{ N/m}$), $x_1$ and $x_3$ oscillate nearly in phase while exchanging energy with $m_2$ via beating.



---

## 20-sim SIDOPS code

```sidops
parameters
    // Masses and Spring Stiffnesses
    real m1 = 15.0 {kg};
    real m2 = 30.0 {kg};
    real m3 = 15.0 {kg};
    real k1 = 50.0 {N/m};
    real k2 = 100.0 {N/m};
    real k3 = 50.0 {N/m};
    real k4 = 20.0 {N/m};
    real k5 = 70.0 {N/m};
    real k6 = 10.0 {N/m};

    // Initial Conditions
    real x1_0 = 0.0 {m};
    real x2_0 = 0.0 {m};
    real x3_0 = 0.0 {m};
    real v1_0 = 0.0 {m/s};
    real v2_0 = 0.2 {m/s};
    real v3_0 = 0.0 {m/s};

    // Optional Damping, Gravity, and External Excitation
    real b1 = 0.0 {N.s/m};
    real b2 = 0.0 {N.s/m};
    real b3 = 0.0 {N.s/m};
    real g = 0.0 {m/s2};
    real F_ext = 0.0 {N};
    real freq = 1.0 {Hz};

variables
    real x1 {m}, x2 {m}, x3 {m};
    real x1_dot {m/s}, x2_dot {m/s}, x3_dot {m/s};
    real x1_dot_dot {m/s2}, x2_dot_dot {m/s2}, x3_dot_dot {m/s2};
    real F_in {N};
    real T {J}, V {J}, E_total {J};

equations
    F_in = F_ext * sin(2 * pi * freq * time);

    x1_dot_dot = (1/m1) * (F_in + m1*g - b1*x1_dot - ((k1 + k5 + k6)*x1 - k6*x2 - k5*x3));
    x2_dot_dot = (1/m2) * (m2*g - b2*x2_dot - ((k2 + k4 + k6)*x2 - k6*x1 - k4*x3));
    x3_dot_dot = (1/m3) * (m3*g - b3*x3_dot - ((k3 + k4 + k5)*x3 - k4*x2 - k5*x1));

    x1_dot = int(x1_dot_dot, v1_0);
    x2_dot = int(x2_dot_dot, v2_0);
    x3_dot = int(x3_dot_dot, v3_0);

    x1 = int(x1_dot, x1_0);
    x2 = int(x2_dot, x2_0);
    x3 = int(x3_dot, x3_0);

    T = 0.5 * (m1 * x1_dot^2 + m2 * x2_dot^2 + m3 * x3_dot^2);
    V = 0.5 * (k1 * x1^2 + k2 * x2^2 + k3 * x3^2 + k4 * (x2 - x3)^2 + k5 * (x1 - x3)^2 + k6 * (x1 - x2)^2);
    E_total = T + V;
```

</details>

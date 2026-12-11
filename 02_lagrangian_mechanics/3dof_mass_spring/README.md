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
  $$T = \frac{1}{2}\left(m_1 \dot{x}_1^2 + m_2 \dot{x}_2^2 + m_3 \dot{x}_3^2\right)$$
* **Potential Energy ($V$):**
  $$V = \frac{1}{2}\left(k_1 x_1^2 + k_2 x_2^2 + k_3 x_3^2 + k_4(x_2 - x_3)^2 + k_5(x_1 - x_3)^2 + k_6(x_1 - x_2)^2\right)$$
* **Lagrangian ($L = T - V$):** Applying $\frac{d}{dt}\left(\frac{\partial L}{\partial \dot{x}_i}\right) - \frac{\partial L}{\partial x_i} = 0$ yields the coupled matrix ODE:
  $$\begin{bmatrix} m_1 & 0 & 0 \\ 0 & m_2 & 0 \\ 0 & 0 & m_3 \end{bmatrix} \begin{Bmatrix} \ddot{x}_1 \\ \ddot{x}_2 \\ \ddot{x}_3 \end{Bmatrix} + \begin{bmatrix} k_1 + k_5 + k_6 & -k_6 & -k_5 \\ -k_6 & k_2 + k_4 + k_6 & -k_4 \\ -k_5 & -k_4 & k_3 + k_4 + k_5 \end{bmatrix} \begin{Bmatrix} x_1 \\ x_2 \\ x_3 \end{Bmatrix} = \begin{Bmatrix} 0 \\ 0 \\ 0 \end{Bmatrix}$$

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

![Mass Displacements](displacements.png)
![Energy Conservation](energy_conservation.png)

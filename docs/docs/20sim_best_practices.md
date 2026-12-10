# 20-sim modelling & simulation best practices

Standards and conventions for building, organizing, and validating `.emx` models in this repository.

---

## 1. Submodel architecture

* **Graphical (Iconic) vs. equation (SIDOPS) submodels:**
  * Use **graphical bond graph submodels** (`*_graph.emx`) for standard physical topologies where visual causality inspection is helpful.
  * Use **SIDOPS equation submodels** (`*_eq.emx`) for complex multi-DOF kinematics, modulated transformers ($MTF$), and custom constraint laws.
  * Keep submodel port interfaces identical (`power` ports with matching $e, f$ orientation) when comparing graphical and equation implementations of the same joint.
* **Hierarchy Depth:** Limit nesting to 3 levels (`System -> Subsystem -> Component/Joint`) so port causalities remain easy to trace.

---

## 2. Units & parameter hygiene

* **Strict SI Units:** Never mix units inside a model ($\text{m}, \text{kg}, \text{s}, \text{N}, \text{rad}, \text{N}\cdot\text{m}, \text{V}, \text{A}, \text{Pa}, \text{m}^3/\text{s}$).
* **Centralized Parameters:** Define all physical constants (`m`, `k`, `b`, `J`, `R`, `L`) in the submodel's `parameters` block rather than hardcoding numbers inside equations.
* **Initial Conditions:** Explicitly set initial state values ($p_0$ for $I$-elements, $q_0$ for $C$-elements) in the `initialequations` or `parameters` block before running transient simulations.

---

## 3. Causality & constraint verification checklist

Before committing an `.emx` model to the repository:
1. Run **Check Model** (`Ctrl+M` / Model $\rightarrow$ Check Model) in the 20-sim Editor to verify zero equation/variable mismatches.
2. Inspect **Causal Strokes** visually in the Bond Graph Editor to confirm all $I$ and $C$ elements have integral causality (unless intentional derivative causality is documented).
3. Verify **Power Direction (Half-Arrows):** Ensure power flow arrows point consistently from sources toward sinks/storage so sign conventions in junctions match analytical equations.
4. Check **Constraint Equations:** For multi-body joints, verify that holonomic velocity constraints ($J(q)\dot{q} = 0$) are enforced consistently across both graphical $MTF$ blocks and SIDOPS equation code.

---

## 4. Solver selection guidelines

| System type | Recommended solver | Why |
| :--- | :--- | :--- |
| **Smooth, non-stiff systems** | `Runge-Kutta 4` (fixed step) or `Dormand-Prince` | Fast, accurate energy conservation for standard mechanical/electrical models. |
| **Stiff systems (parasitic $C$/$I$)** | `Backward Differentiation Formula (BDF)` or `Radau IIA` | Remains stable when high-stiffness parasitic elements create fast eigenvalues. |
| **Algebraic loops / DAEs** | `BDF` or `MeBDFi` | Handles Differential-Algebraic Equations (DAEs) arising from kinematic constraints. |

---

## 5. Cross-validation workflow

1. Export simulation time-series data from the 20-sim Simulator (`File -> Export Data -> CSV`).
2. Save the output in the module's `validation/` folder alongside the analytical ODE script (Python/MATLAB).
3. Plot both trajectories on the same axes to verify energy conservation and dynamic response match theoretical Euler-Lagrange predictions.

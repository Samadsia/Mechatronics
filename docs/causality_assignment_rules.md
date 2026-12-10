# Bond Graph Causality Assignment Rules (SCAP)

This reference defines the **Sequential Causality Assignment Procedure (SCAP)** used across all models in this repository to establish valid computational order and detect algebraic loops or kinematic constraints.

---

## 1. Causal Stroke Convention

* **Effort ($e$):** Acts **toward** the causal stroke (bar `|`).
* **Flow ($f$):** Acts **away** from the causal stroke.

---

## 2. Element Causality Preferences

| Element | Preferred Causality | Equation Form | Notes |
| :--- | :--- | :--- | :--- |
| **Effort Source ($Se$)** | Effort output (mandatory) | $e = E(t)$ | Causal stroke placed **away** from $Se$. |
| **Flow Source ($Sf$)** | Flow output (mandatory) | $f = F(t)$ | Causal stroke placed **at** $Sf$. |
| **Inertia ($I$)** | Integral causality | $f = \frac{1}{I} \int e \, dt$ | Effort in, flow out (stroke **at** $I$). |
| **Compliance ($C$)** | Integral causality | $e = \frac{1}{C} \int f \, dt$ | Flow in, effort out (stroke **away** from $C$). |
| **Resistor ($R$)** | Indifferent (arbitrary) | $e = R \cdot f$ or $f = \frac{1}{R} e$ | Chosen last to complete junction rules. |
| **Transformer ($TF$)** | $1$ effort in, $1$ flow in | $e_2 = m e_1, \; f_1 = m f_2$ | One stroke at $TF$, one stroke away from $TF$. |
| **Gyrator ($GY$)** | Both efforts in or both flows in | $e_2 = r f_1, \; e_1 = r f_2$ | Both strokes at $GY$, or both away from $GY$. |

---

## 3. Junction Rules

* **$0$-Junction (common effort):**
  * **Exactly one** bond sets the effort (one causal stroke pointing **into** the $0$-junction).
  * All remaining bonds have strokes **away** from the junction.
* **$1$-Junction (Common Flow):**
  * **Exactly one** bond sets the flow (one causal stroke pointing **away** from the $1$-junction).
  * All remaining bonds have strokes **into** the junction.

---

## 4. Sequential causality assignment procedure (SCAP)

1. **Assign Fixed Sources:** Assign mandatory causality to all $Se$ and $Sf$ elements, propagating implications through $0$, $1$, $TF$, and $GY$ junctions immediately.
2. **Assign Storage Elements (Integral):** Assign preferred **integral causality** to all $I$ and $C$ elements one by one, propagating junction constraints after each assignment.
3. **Assign Resistors ($R$):** Assign arbitrary causality to remaining unassigned $R$ elements to satisfy junction rules.
4. **Resolve Remaining Bonds:** Assign causality to any remaining internal bonds while respecting junction rules.

---

## 5. Handling Causality Conflicts

* **Derivative Causality ($I$ or $C$ forced into differentiation):**
  * *Cause:* Rigid kinematic constraints (e.g., two masses rigidly coupled via a joint or $MTF$).
  * *Resolution 1 (Physical):* Insert a high-stiffness parasitic compliance ($C$-element) at the joint to restore integral causality.
  * *Resolution 2 (Analytical):* Formulate joint constraints using Lagrange multipliers inside a SIDOPS equation submodel.
* **Algebraic Loops (Arbitrary $R$-causality paths):**
  * *Cause:* Direct static dependency between dissipative elements without intermediate storage.
  * *Resolution:* Break the loop with a small parasitic $I$ or $C$ element, or solve simultaneously via 20-sim's implicit solver.

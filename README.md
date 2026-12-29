# Lake Eutrophication Dynamics: From 2D to 4D ODE Modeling

A mathematical modeling project exploring aquatic **eutrophication** through coupled systems of ordinary differential equations (ODEs). Starting from a minimal 2D nutrient–algae model with analytical stability analysis, the project extends to a 4D system incorporating dissolved oxygen and fish biomass to simulate algal blooms, hypoxia, and ecological collapse.

## Project Overview

1. **2D Model (Nutrients & Algae):** Analytical study of equilibria, Jacobian stability (trace–determinant criterion), and the transcritical bifurcation driven by agricultural nutrient runoff.
2. **4D Model (Nutrients, Algae, Oxygen & Fish):** Numerical simulation comparing a healthy pond regime with a eutrophication crisis characterized by microbial oxygen depletion and hypoxia-induced fish mortality.

---

## 1. 2D Model: Nitrogen and Algae

$$\begin{cases} 
\dfrac{dN}{dt} = I - \alpha \left( r \cdot \dfrac{N}{K + N} \cdot A \right) - d \cdot N \\ 
\dfrac{dA}{dt} = \left( r \cdot \dfrac{N}{K + N} \cdot A \right) - m \cdot A 
\end{cases}$$

* **State variables:** Nitrogen content $N(t)$ and algae biomass $A(t)$.
* **Key findings:**
  * Algae-free equilibrium: $E_0 = (I/d, \; 0)$.
  * Coexistence equilibrium: $E_1 = \left(\dfrac{mK}{r - m}, \; \dfrac{1}{\alpha m}\left(I - \dfrac{dmK}{r - m}\right)\right)$.
  * **Transcritical bifurcation:** When nutrient input $I$ exceeds the critical threshold $I_c = \dfrac{dmK}{r-m}$, $E_0$ loses stability (saddle point) and $E_1$ emerges as locally asymptotically stable ($\text{Tr}(J) < 0$, $\det(J) > 0$). Notably, at $E_1$, excess nitrogen input increases $A^*$ rather than $N^*$.

---

## 2. 4D Model: Eutrophication & Hypoxia

$$\begin{cases} 
\dfrac{dN}{dt} = I - \alpha \cdot \phi_A(N) A - d \cdot N \\ 
\dfrac{dA}{dt} = \phi_A(N) A - m_A A - \dfrac{1}{Y_F} \phi_F(A) F \\ 
\dfrac{dO}{dt} = k_{\text{rea}}(O_{\text{sat}} - O) + \beta_p \phi_A(N) A - \beta_d m_A A - \beta_r F \\ 
\dfrac{dF}{dt} = \phi_F(A) F - \left(m_F + \mu_{\text{hyp}}(O)\right) F 
\end{cases}$$

with:
* **Algae growth (Monod):** $\phi_A(N) = r_A \dfrac{N}{K_A + N}$
* **Fish grazing (Holling Type II):** $\phi_F(A) = r_F \dfrac{A}{K_F + A}$
* **Hypoxia mortality:** $\mu_{\text{hyp}}(O) = \mu_{\max} \cdot \max\left(0, \dfrac{O_{\text{crit}} - O}{O_{\text{crit}}}\right)$

### Simulated Scenarios
* **Healthy Pond ($I = 1.2$):** Moderate algae growth, dissolved oxygen remains well above the critical threshold ($O_{\text{crit}} = 4.0$), and fish coexist stably.
* **Eutrophication Crisis ($I = 6.0$):** High nutrient loading triggers an algal bloom; subsequent decomposition depletes dissolved oxygen below $O_{\text{crit}}$, causing hypoxia-induced fish collapse.

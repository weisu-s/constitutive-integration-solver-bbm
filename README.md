# Elasto-plastic Constitutive Integration and Numerical Experiment Platform (Barcelona Basic Model)


![stress path animation](animation/stress_path.gif)

![demo animation](demo/constitutive_integration_bbm_demo.gif)

## 1. Problem Formulation

Constitutive models define the stress–strain relationship of materials. When loaded beyond the elastic range, the deformation of many engineering materials cannot be fully recovered after unloading. This irreversible and history-dependent stress-strain behavior is commonly modeled using elasto-plastic constitutive frameworks. In finite element analysis, this nonlinear response is computed through constitutive integration (stress update) algorithms driven by strain increments.

### 1.1 ODE Formulation of the Constitutive Integration  

$$
\begin{aligned}
\frac{d}{d\varepsilon}
\begin{bmatrix}
\sigma \\
state
\end{bmatrix}
&= f(\sigma, state) \quad \text{(nonlinear evolution equation)} \\
F(\sigma, state) &= 0 \quad \text{(yield surface acts as algebraic constraint)}
\end{aligned}
$$

The two equations above present the constitutive integration as a strain-driven constrained dynamical system.  
The detailed interpretation and expanded form are given below.  

Given the current stress and state variables:  

$$
(\sigma_n, state_n)
$$  

and a strain increment:

$$
\Delta\varepsilon
$$   

compute the updated stress and state variables:  

$$
(\sigma_{n+1}, state_{n+1})
$$

by integrating the constitutive evolution equations below along the strain path:  

$$
\frac{d}{d\varepsilon}
\begin{bmatrix}
\sigma \\
state
\end{bmatrix}
=f(\sigma, state)
$$

where 

$$
f(\sigma, state) =
\begin{cases}
\left[\begin{array}{c}
D_e(\sigma, state) \\
0
\end{array}\right] & \text{elastic} \\
\\
\left[\begin{array}{c}
D_{ep}(\sigma, state) \\
H(\sigma, state)
\end{array}\right] & \text{plastic}
\end{cases}
$$

$D_e(\sigma, state)$ and $D_{ep}(\sigma, state)$ denote the elastic and elasto-plastic tangent operators, respectively. $H(\sigma, state)$ describes the evolution of internal variables (hardening law).

Integrating the constitutive evolution equations over the strain increment gives the following integral form: 

$$
\begin{bmatrix}
\sigma_{n+1}\\
state_{n+1}
\end{bmatrix}=
\begin{bmatrix}
\sigma_n\\
state_n
\end{bmatrix}+
\int_{\varepsilon_n}^{\varepsilon_{n+1}}
\begin{bmatrix}
D_{ep}(\sigma,state)\\
H(\sigma,state)
\end{bmatrix}
d\varepsilon
$$

The integral is expressed using the elasto-plastic operator, since elastic evolution does not involve internal variable updates.

This nonlinear evolution is subject to the yield surface constraint:

$$
F(\sigma, state)=0
$$

### 1.2  Sources of Strong Nonlinearity in Elasto-plastic Constitutive Integration
- State-dependent tangent stiffness
- Change in tangent stiffness at yielding between elastic and plastic regimes
- Evolution of the yield surface driven by internal variables


### 1.3 Integration Strategy  

- Heun's (Modified Euler) method with adaptive error-controlled substepping for plastic integration

The algorithm follows the procedure described in Potts & Zdravković (1999).

### 1.4 Selected Model: Barcelona Basic Model (BBM)
- Representative elasto-plastic constitutive model for unsaturated soils and widely adopted in the modeling of unsaturated soil constitutive behavior
- Suction-dependent hardening introduces additional state variables and derivative terms in the constitutive formulation, increasing the complexity of constitutive integration
- Requires user-defined implementation in commercial finite element method (FEM) software
- The modular codebase is structured to support extension to other elasto-plastic constitutive models

   ---

## 2. Algorithm Implementation and Software Architecture
### 2.1 Overall Algorithm Flowchart
![Algorithm diagram](diagrams/constitutive_integration_flowchart.png)

### 2.2 Flowchart of the Modified Euler Method with Adaptive Error-Controlled Substepping 
![Modified Euler flow](diagrams/modified_euler_method_adaptive_substepping_flowchart.png)

### 2.3 Overall Function Call Graph
![Function call Graph](diagrams/function_call_graph.png)

### 2.4 Layered Architecture and File-Level Dependency Diagram
![File Dependency Diagram](diagrams/layered_architecture_file_dependencies.png)

---

## 3.	Numerical Experiment Design 

| Group | Purpose | Fixed Parameters | Compared Values |
|:------:|---------|------------------|----------------|
| 1 | Sensitivity to integration step size (convergence and stability) | `p₀* = 200 kPa`,<br>`s = 100 kPa`,<br>`SSTOL = 1e-5` | `Δε₃₃ = 1e-4, 1e-3, 1e-2, 1e-1` |
| 2 | Sensitivity to substepping tolerance (SSTOL) | `p₀* = 200 kPa`,<br>`s = 100 kPa`,<br>`Δε₃₃ = 1e-2` | `SSTOL = 1e-5, 1e-4, 1e-3` |
| 3 | Influence of initial state variable p₀* (physical response) | `s = 100 kPa`,<br>`Δε₃₃ = 1e-4`,<br>`SSTOL = 1e-5` | `p₀* = 50, 100, 200 kPa` |
| 4 | Influence of matric suction s (physical response) | `p₀* = 200 kPa`,<br>`Δε₃₃ = 1e-4`,<br>`SSTOL = 1e-5` | `s = 100, 200, 300 kPa` |

All other parameters are kept at their default values and remain consistent within each group.

---

## 4. Stress Path and Yield Surface (State Evolution Animation) 
Stress path and yield surface evolution under a representative loading condition:
![animation](animation/stress_path.gif)

The simulated stress path is physically consistent with the expected elasto-plastic behavior:  
- Initially elastic: stress state evolves inside the initial yield surface ($F<0$).
- At yielding: stress state remains on the evolving yield surface ($dF = 0$).  
The stress path appears close to the initial yield surface, because the yield surface changes only slightly at this stage.
- Hardening stage: yield surface expands (internal variable $p_0^{*}$ increase), and the stress path follows a relative stable direction governed by the plastic flow rule. 

---
  
## 5.	Numerical Experiment Results
### 5.1 Sensitivity to Integration Step Size (Strain Increment)
Applied strain increment: $\Delta \varepsilon_{33}=10^{-4}, 10^{-3}, 10^{-2}$
![strain increment size](experiments/01_step_size_sensitivity.png)
**In this project, *Efficiency* shown in the Graphical User Interface is defined as the ratio of accepted substeps to total substeps.**


$\Delta \varepsilon_{33}=10^{-1}$
![strain increment size](experiments/01_step_size_failure.png)

- The simulated curves obtained with different step sizes (strain increment size) almost overlap, demonstrating numerical convergence with respect to the strain increment size.

- Larger step sizes result in shorter runtimes because they significantly reduce the total number of strain increments and the associated overhead from elastic trial, loading/unloading checks, and elastic fraction calculation.

- Larger step sizes lead to fewer rejected substeps, resulting in higher efficiency.

- However, when the step size becomes excessively large (e.g., 1e-1), the adaptive substepping fails within the allowed substep attempts, indicating a practical limit for the global step size.

### 5.2 Sensitivity to Substepping Tolerance (SSTOL)
$SSTOL=10^{-5}, 10^{-4}, 10^{-3}$
![SSTOL](experiments/02_sstol_sensitivity.png)


- The simulated curves obtained with SSTOL values of 1e-5, 1e-4 and 1e-3 almost overlap, indicating convergence with respect to the substep tolerance within this range.

- Using an excessively small tolerance (e.g., 1e-5) significantly increases the number of substeps and runtime without noticeable improvement in the computed response.

- Moderate tolerance values (e.g., 1e-4 and 1e-3) provide a good balance between computational efficiency and accuracy.


### 5.3 Effects of Initial Internal State Variable p₀* and Matric Suction s (Physical Consistency)

$p_0^*=200, 100, 50$ kPa
![p0*](experiments/03_hardening_parameter_effect.png)
$s=100, 200, 300$ kPa
![s](experiments/4_effects_of_suction,s=100,200,300.png)

The simulated responses are consistent with the expected behavior of the Barcelona Basic Model (BBM):

- Increasing $p_0^{*}$ and $s$ enlarges the yield surface in the $p-q$ stress space, leading to higher peak stress.

- A larger yield surface delays the onset of plastic deformation, so the stress state remains in the elastic domain for a longer portion of the loading process.

### 5.4 Sanity Checks on Physical Behavior
#### 5.4.1 Saturated Condition (matric suction s = 0)
- At zero matric suction, the BBM reduces to the Modified Cam Clay (MCC) model.

- A larger initial hardening parameter $p_0^*$ leads to yielding at a higher stress level, consistent with the expected behavior of the model.


![pure wetting](experiments/saturated_soils_under_varying_hardening_parameter.png)

#### 5.4.2 Pure Wetting Condition (Hydro-mechanical Coupling)
A pure wetting path ($\Delta \varepsilon$ = 0, $\Delta s$ < 0) was used to check the matric suction-dependent elastic response of the BBM implementation.
![pure wetting](experiments/pure_wetting.png)

The increase in specific volume during wetting (decrease in suction) is consistent with the matric suction-dependent swelling behavior predicted by the BBM model.

## 6. Demo Video
The demo illustrates numerical experiments with the BBM constitutive integration solver:
- Oedometer tests with varying integration step size $\Delta \varepsilon_{33}$ (one-dimensional compression) 
- Oedometer tests with different initial internal variable $p_0^{*}$  

▶ [Watch Demo (YouTube)](https://youtu.be/jmR2P-bNt1A)  

---

## Appendix
#### Elasto-plastic tangent stiffness matrix

```math
d\boldsymbol{\sigma}
= \mathbf{D}^{ep,\varepsilon}\, d\boldsymbol{\varepsilon}
+ \mathbf{D}^{ep,s}\, ds
```

```math
\mathbf{D}^{ep,\varepsilon}
= \mathbf{D}^e
- \frac{
\mathbf{D}^e
\left( \dfrac{\partial Q}{\partial \boldsymbol{\sigma}} \right)
\left( \dfrac{\partial F}{\partial \boldsymbol{\sigma}} \right)^{\!T}
\mathbf{D}^e
}{
\left( \dfrac{\partial F}{\partial \boldsymbol{\sigma}} \right)^{\!T}
\mathbf{D}^e
\left( \dfrac{\partial Q}{\partial \boldsymbol{\sigma}} \right)
- \dfrac{\partial F}{\partial p_0^{*}}
\dfrac{\partial p_0^{*}}{\partial \varepsilon_v^p}
\, \mathbf{m}^{T}
\left( \dfrac{\partial Q}{\partial \boldsymbol{\sigma}} \right)
}
```


```math
\mathbf{D}^{ep,s}
=
\frac{
\mathbf{D}^e
\left( \dfrac{\partial Q}{\partial \boldsymbol{\sigma}} \right)
\left[
\dfrac{\partial F}{\partial s}
- \dfrac{1}{3}
\left( \dfrac{\partial F}{\partial \boldsymbol{\sigma}} \right)^{\!T}
\mathbf{D}^e \mathbf{m}
\dfrac{\kappa_s}{(p_a + s)\nu}
\right]
}{
\left( \dfrac{\partial F}{\partial \boldsymbol{\sigma}} \right)^{\!T}
\mathbf{D}^e
\left( \dfrac{\partial Q}{\partial \boldsymbol{\sigma}} \right)
- \dfrac{\partial F}{\partial p_0^{*}}
\dfrac{\partial p_0^{*}}{\partial \varepsilon_v^p}
\, \mathbf{m}^{T}
\left( \dfrac{\partial Q}{\partial \boldsymbol{\sigma}} \right)
}
-
\dfrac{1}{3}
\mathbf{D}^e \mathbf{m}
\dfrac{\kappa_s}{(p_a + s)\nu}
```


#### Hardening law (evolution of internal state variables)

```math
dp_0^{*}
= \mathbf{H}^{\varepsilon}\, d\boldsymbol{\varepsilon}
+ \mathbf{H}^{s}\, ds
```

```math
\mathbf{H}^{\varepsilon}
=
\frac{
\dfrac{\partial p_0^{*}}{\partial \varepsilon_v^{p}}\;
\mathbf{m}^{T}
\left( \dfrac{\partial Q}{\partial \boldsymbol{\sigma}} \right)
\left( \dfrac{\partial F}{\partial \boldsymbol{\sigma}} \right)^{\!T}
\mathbf{D}^{e}
}{
\left( \dfrac{\partial F}{\partial \boldsymbol{\sigma}} \right)^{\!T}
\mathbf{D}^{e}
\left( \dfrac{\partial Q}{\partial \boldsymbol{\sigma}} \right)
- \dfrac{\partial F}{\partial p_0^{*}}
\dfrac{\partial p_0^{*}}{\partial \varepsilon_v^{p}}
\, \mathbf{m}^{T}
\left( \dfrac{\partial Q}{\partial \boldsymbol{\sigma}} \right)
}
```


```math
\mathbf{H}^{s}
=
\frac{
\dfrac{\partial p_0^{*}}{\partial \varepsilon_v^{p}}\;
\mathbf{m}^{T}
\left( \dfrac{\partial Q}{\partial \boldsymbol{\sigma}} \right)
\left[
\dfrac{\partial F}{\partial s}
- \dfrac{1}{3}
\left( \dfrac{\partial F}{\partial \boldsymbol{\sigma}} \right)^{\!T}
\mathbf{D}^{e}\mathbf{m}
\dfrac{\kappa_s}{(p_a + s)\nu}
\right]
}{
\left( \dfrac{\partial F}{\partial \boldsymbol{\sigma}} \right)^{\!T}
\mathbf{D}^{e}
\left( \dfrac{\partial Q}{\partial \boldsymbol{\sigma}} \right)
- \dfrac{\partial F}{\partial p_0^{*}}
\dfrac{\partial p_0^{*}}{\partial \varepsilon_v^{p}}
\, \mathbf{m}^{T}
\left( \dfrac{\partial Q}{\partial \boldsymbol{\sigma}} \right)
}
```

#### Normalized yield function

```math
F_{\text{norm}} = q'^2 - M^2\, p'\,(1 - p') = 0
```



## References  
Potts, D. M., & Zdravković, L. (1999). Finite Element Analysis in Geotechnical Engineering: Theory. Thomas Telford.  

Alonso, E. E., Gens, A., & Josa, A. (1990). A constitutive model for partially saturated soils. Géotechnique, 40(3), 405–430.  

Sołowski, W. T., & Gallipoli, D. (2010). Explicit stress integration with error control for the Barcelona Basic Model: Part I: Algorithms formulations. Computers and Geotechnics, 37(1–2), 59–67.
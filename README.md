# Energy Dissipating Flows for Solving Nonlinear Eigenpair Problems

Code repository for **["Energy dissipating flows for solving nonlinear eigenpair problems"](https://doi.org/10.1016/j.jcp.2018.09.012)**
by [Ido Cohen](https://idocohen.co.il/) and [Guy Gilboa](https://guygilboa.net.technion.ac.il/),
Technion – Israel Institute of Technology. Published in *Journal of Computational Physics*, vol. 375, pp. 1138–1158, 2018.
[Download](https://github.com/IdoCohenPhD/Energy-dissipating-flows-for-solving-nonlinear-eigenpair-problems/archive/refs/heads/master.zip)

This MATLAB code solves a **nonlinear eigenpair problem** $`T(u) = \lambda\, Q(u)`$ with a flow that dissipates energy
and converges to an eigenfunction. The example finds a **soliton of the Korteweg–de Vries (KdV) equation**, starting
from a noisy initial condition.

<p align="center"><img src="images/kdv_evolution.gif" width="560" /></p>
<p align="center"><em>Evolution of the flow (from <code>KdVEvolution.mp4</code>): the reference soliton (blue), the noisy initial condition (orange) and the current state of the flow (black).</em></p>

---

## Method

**1. The eigenpair problem.** A travelling wave $`u(x - ct)`$ of the KdV equation $`u_t + u\,u_x + u_{xxx} = 0`$ satisfies,
after integrating once,

```math
-u'' = Q(u), \qquad Q(u) = -c\,u + \tfrac{1}{2} u^2 .
```

The code looks for eigenpairs of the more general problem

```math
T(u) = \lambda\, Q(u), \qquad T(u) = -\Delta u ,
```

where $`\Delta`$ is the discrete second derivative with Neumann boundary conditions, on $`[-2\pi, 2\pi]`$ with 127 points.

**2. Eigenvalue estimate.** At each iteration the eigenvalue is estimated by the Rayleigh-type quotient

```math
\lambda_k = \frac{\langle T(u_k), u_k \rangle}{\langle Q(u_k), u_k \rangle} .
```

**3. The flow.** The state moves along the residual of the eigenpair equation,

```math
e_k = -T(u_k) + \lambda_k\, Q(u_k), \qquad u_{k+1} = u_k + \frac{\Delta x^2}{4}\, e_k ,
```

followed by a projection (`zeroQ.m`) that enforces the constraint

```math
\sum_x Q(u)(x) = 0 .
```

Along the flow the energy

```math
J(u) = \tfrac{1}{2} \langle T(u), u \rangle = \tfrac{1}{2} \lVert \nabla u \rVert^2
```

decreases at every iteration.

**4. Stopping rule.** The flow stops when $`T(u_k)`$ and $`Q(u_k)`$ are aligned, meaning the angle between them is
(almost) $`0^\circ`$ or $`180^\circ`$:

```math
\angle\bigl(T(u_k), Q(u_k)\bigr) < 10^{-4}\ \text{degrees}.
```

At that point $`u^* = u_k`$ is an eigenfunction and $`\lambda^* = \lambda_k`$ its eigenvalue.

---

## Results

<p align="center"><img src="images/kdv_result.png" width="950" /></p>

Result of `CohenGilboaFlow_Korteweg.m` (noise level 0.2):

- **(a)** The noisy initial condition $`u_0`$ and the eigenfunction $`u^*`$ found by the flow. It is a smooth, soliton-shaped
  eigenfunction, with eigenvalue $`\lambda^* \approx 1.531`$. The reference soliton used to create the input has $`\lambda = 2`$.
- **(b)** The normalized $`-\Delta u^*`$ and $`Q(u^*)`$ coincide, so $`u^*`$ solves the eigenpair equation.
- **(c)** The pointwise quotient $`-\Delta u^* / Q(u^*)`$ equals $`\lambda^*`$ everywhere.

<p align="center"><img src="images/kdv_angle.png" width="520" /></p>

The angle between $`-\Delta u_k`$ and $`Q(u_k)`$ decreases from about $`89^\circ`$ to $`10^{-4}`$ degrees in 2,851 iterations,
while the energy $`J(u_k)`$ decreases monotonically from 682 to 29.8.

The figures above were produced with a line-by-line Python re-implementation of `CohenGilboaFlow_Korteweg.m` and `zeroQ.m`,
not with MATLAB itself. The noise realization differs from MATLAB's `rng(41001)`, so the exact numbers may differ slightly.
The animation is made from the MATLAB output `KdVEvolution.mp4`.

---

## Requirements

- MATLAB. No toolboxes are needed.

## Directory tree

```
Energy-dissipating-flows-for-solving-nonlinear-eigenpair-problems
├── CohenGilboaFlow_Korteweg.m        # main experiment: KdV soliton from a noisy initial condition (noise 0.2)
├── CohenGilboaFlow_Korteweg_Clip.m   # same flow with stronger noise (0.6); records every iteration to a video
├── zeroQ.m                           # projection onto the constraint sum(Q(u)) = 0
├── KdVEvolution.mp4                  # video of the flow, produced by CohenGilboaFlow_Korteweg_Clip.m
└── images/                           # figures used in this README
```

## Run algorithm

Run the scripts from the repository root:

```matlab
% Main experiment
CohenGilboaFlow_Korteweg

% Same flow with stronger noise, saving a video of every iteration
CohenGilboaFlow_Korteweg_Clip
```

`CohenGilboaFlow_Korteweg_Clip.m` writes `KdVEvolution.avi`, one frame per iteration.
It stops at a looser tolerance of $`2^\circ`$.

Main parameters, set at the top of each script:

| Parameter | Meaning |
|-----------|---------|
| `N_std` | Standard deviation of the noise added to the initial condition. |
| `beta`, `c` | Soliton parameters: $`c = 4\beta^2`$, amplitude $`\alpha = 12\beta^2`$. |
| `dTheta` | Grid spacing $`\Delta x`$ on $`[-2\pi, 2\pi]`$. |

## Citation

If you find our work useful, please cite our paper:

```bibtex
@article{cohen2018energy,
  title     = {Energy dissipating flows for solving nonlinear eigenpair problems},
  author    = {Cohen, Ido and Gilboa, Guy},
  journal   = {Journal of Computational Physics},
  volume    = {375},
  pages     = {1138--1158},
  year      = {2018},
  publisher = {Elsevier},
  doi       = {10.1016/j.jcp.2018.09.012}
}
```

Feel free to open issues here or contact me via the e-mail on my personal page.

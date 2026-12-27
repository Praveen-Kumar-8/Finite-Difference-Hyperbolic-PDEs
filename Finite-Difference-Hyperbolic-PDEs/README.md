# Finite Difference Methods for a Hyperbolic PDE System

A computational physics group project implementing and comparing finite-difference schemes for a one-dimensional coupled hyperbolic system. The project includes a Lax–Friedrichs solver, a central-difference comparison, and animated visualizations of the density and velocity fields.

## Problem formulation

The system studied is

\[
\frac{\partial \rho}{\partial t}+\frac{\partial u}{\partial x}=0,
\qquad
\frac{\partial u}{\partial t}+\frac{\partial \rho}{\partial x}=0.
\]

It can be written in vector form as \(q_t + A q_x = 0\), where

\[
q=\begin{bmatrix}\rho\\u\end{bmatrix},\qquad
A=\begin{bmatrix}0&1\\1&0\end{bmatrix}.
\]

The matrix has two distinct real eigenvalues, \(+1\) and \(-1\), so the system is strictly hyperbolic.

The computational domain is \(x\in[-1,1]\). The initial data is discontinuous at \(x=0\):

- \(\rho(x,0)=0.1\) for \(x\leq0\), and \(10\) for \(x>0\).
- \(u(x,0)=2\) for \(x\leq0\), and \(1\) for \(x>0\).

Zero-gradient (outflow) boundary conditions are implemented using ghost-cell values copied from the boundary cells.

## Numerical methods

### 1. Lax–Friedrichs scheme

The primary implementation is `src/lax_friedrichs.py`. It uses the Lax–Friedrichs update, which combines a spatial average with a centered flux difference. For this system, the update is applied to both \(\rho\) and \(u\).

The simulation uses 2,000 spatial intervals, a time step satisfying the selected CFL number \(\Delta t/\Delta x=0.8\), and evolves to approximately \(t=1.5\). The script stores selected time snapshots and animates the density and velocity profiles.

### 2. Central-difference comparison

`src/central_difference.py` implements a forward-time, centered-space update for comparison with Lax–Friedrichs. The results illustrate that a straightforward explicit central-difference discretization for this hyperbolic system is numerically unstable; the scheme can amplify numerical errors rather than damp them.

## Repository structure

```text
Finite-Difference-Hyperbolic-PDEs/
├── src/
│   ├── lax_friedrichs.py
│   └── central_difference.py
├── docs/
│   ├── project_solution.pdf
│   └── project_presentation.pdf
├── requirements.txt
├── .gitignore
└── README.md
```

## Requirements

- Python 3.9+
- NumPy
- Matplotlib

Install dependencies:

```bash
python -m pip install -r requirements.txt
```

## Run

Run the primary Lax–Friedrichs simulation:

```bash
python src/lax_friedrichs.py
```

Run the central-difference comparison:

```bash
python src/central_difference.py
```

Each script computes the numerical solution and opens an animated Matplotlib visualization. A graphical environment is required to display the animation.

## Analysis and supporting material

The `docs/` directory contains the project presentation and the written mathematical solution. The written solution discusses the hyperbolicity of the system and derives the modified-equation interpretation of Lax–Friedrichs, including its artificial diffusion term. This numerical diffusion helps suppress oscillations but also smears sharp discontinuities.

## Scope and attribution

This repository organizes the code and supporting material from a computational physics group project. The included presentation identifies the original team members. Contributions should be attributed according to the work actually performed by each team member.

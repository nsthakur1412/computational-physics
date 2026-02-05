# Numerical Solution of the 1D Schrödinger Equation

This project numerically solves the time-independent Schrödinger equation
in one dimension using the finite difference method.

Natural units are used: ℏ = 1, m = 1.

## Equation
-(1/2) d²ψ/dx² + V(x)ψ = Eψ

## Method
- Space discretized on a uniform grid
- Second derivative approximated using finite differences
- Hamiltonian constructed as a matrix
- Eigenvalues and eigenfunctions obtained using matrix diagonalization

## Potential Studied
Harmonic oscillator:
V(x) = (1/2) x²

## Results
- Eigenvalues match analytical spectrum:
  E_n = n + 1/2
- Correct node structure observed in eigenfunctions
- Probability densities |ψ|² behave as expected

## Tools Used
Python, NumPy, Matplotlib, Jupyter Notebook

## Outcome
This project demonstrates numerical solution and validation
of a quantum mechanical eigenvalue proble																																				

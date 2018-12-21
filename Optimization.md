# Numerical optimization by Jorge Nocedal

<a href="https://www.codecogs.com/eqnedit.php?latex=min_{x\in&space;R^{n}}&space;f(x)&space;\text{&space;subject&space;to&space;}&space;c_i(x)&space;=&space;0,&space;i&space;\in&space;E,&space;c_i(x)&space;\geq&space;0,&space;i&space;\in&space;I" target="_blank"><img src="https://latex.codecogs.com/gif.latex?min_{x\in&space;R^{n}}&space;f(x)&space;\text{&space;subject&space;to&space;}&space;c_i(x)&space;=&space;0,&space;i&space;\in&space;E,&space;c_i(x)&space;\geq&space;0,&space;i&space;\in&space;I" title="min_{x\in R^{n}} f(x) \text{ subject to } c_i(x) = 0, i \in E, c_i(x) \geq 0, i \in I" /></a>

Where I and E are sets of indices, x are the variables and f is the objective function

## Learning

When both the objective function and all the constraints are linear functions of x, the problem is a linear programming problem.

Linear programs are convex programs, and therefore all local solutions are global solutions.

Stochastic optimization optimize the expected performance of the model, for deterministic optimization problems the model is fully specified.

**Convex programming** : 

- objective function is convex
- equality constraints are linear
- inequality constraints are concave

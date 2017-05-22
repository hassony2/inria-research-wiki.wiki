Grasps
======


# Contacts

## Hard Contact

Force exerted only normally to the surface

## Frictional Contact

Force can be exerted normally and tangentially

## Soft Contact

Finger can exert a pure torsional moment


# Closure Properties

# Equilibrium


**Defintion** 

- The contact forces and moments satisfy the contact constraints

- The object is in *static equilibrium* : Wc + g = 0 with g external wrench, W wrench matrix (what is really the wrench matrix?), c vector of wremch intensities

- sum of normal forces \ge 0

- Frictional Coulomb inequality if frictional contact

# Force closure

For any arbitrary wrench it is in equilibrium

The forces applied at the contact points ensure the object immobility

Force closure implies that for any arbitrary wrench \w there exists an intensity vector \lambda such that W\lambda = \w

Force closure =/=> stability (what happens when perturbation from equilibrium occurs)

# Form closure

Force closed with frictionless contact:

\exist \lambda > 0 such that W\lambda = 0

Form closure ==> Force closure

## Force Analysis

internal forces : contact forces lying in the nullspace of the grasp matrix W

Exists a unique decomposition of grasp forces into internal and equilibrating forces.

**force distribution problem** : find actuator or contact forces required by the task while preventing slip

## Stability

Grasp is stable if the stiffness matrix is positive definite (stiffness matrix?)

## Independent contact regions (ICRs)

Set of regions where each finger can be independently placed anywhere without the grasp loosing force-closure property

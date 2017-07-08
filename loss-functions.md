# Loss functions

## Soft max

Differentiable version of argmax

Formula : e^(x_i)/sum_{j}{e^{x_j}}

If one of the x_j is much higher then the others, the values will be close to 0 for all except the j index, for which the value will be close to one.

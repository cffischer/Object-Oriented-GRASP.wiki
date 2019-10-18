# Algorithms for Objects in RMCDHF

RMCDHF has two phases:

1. Optimizing the orbitals from their potentials, say V
2. Getting the expansion coefficients, from eigenvectors and energies of the interaction matrix, say M

Both are based on the energy expression.  In Phase M we have the expression

  E =  \Sum_i \Sum_j c_i c_j < i | H | J>  where <i|H|j> = \sum_m a_m \times Integral-value(type, label_m) 

whereas in the Phase V we need

  E = \Sum_m  weight_m(type, label_m)  Int(type, label_m)  (not the value, just the coefficient weight_m)

where 
  weight_m(type, label_m) = \sum_i\sum_j c_i c_j a_m  .

If you have different types on  integrals, computing weight_m will be more complicated, but may be easier to understand.


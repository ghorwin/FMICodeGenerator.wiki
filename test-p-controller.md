
#### State-less P-controller

`tests/check/p_control`


- input: real, continuous, T (temperature in K)
- output: real, continuous, P (heating power in W)
- parameter: real, fixed, initial=exact, k_p (P-control constant)

Logic: 

     P = k_p * T

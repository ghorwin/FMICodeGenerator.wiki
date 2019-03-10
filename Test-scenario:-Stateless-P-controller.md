# Generating the FMU

1. run `scripts/main.py` to start the generator

## Basic Properties

2. enter **P_Control** as model name
3. select target directory, for example `/home/<MyUser>/FMUs`
4. optionally enter a description



File: `tests/check/p_control`



- input: real, continuous, T (temperature in K)
- output: real, continuous, P (heating power in W)
- parameter: real, fixed, initial=exact, k_p (P-control constant)

Logic: 

     P = k_p * T

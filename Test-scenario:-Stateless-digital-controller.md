## Description

In the first test case, the output variables only depend on the input variable and fixed parameters. In this test case, an internal state (local parameter) is used, additionally. This state is only modified through the FMU itself, and thus needs to be correctly stored and restored during FMU setback (rollback) in iterating master algorithms.

To test this, we first go through the FMU generation step-by-step, show the code implementation and then run the FMU through an adaptive step master algorithm.

## FMU Generation

Use the following properties for the FMU generation:

- name: 'digital_control'
- input var: real, continuous, T (temperature in K)
- output var: real, continuous, P (heating power in W)
- parameter: real, fixed, P_on (heating power in W)
- parameter: real, fixed, T_low (heating on)
- parameter: real, fixed, T_high (heating off)
- parameter: real, fixed, delay (min time in [s] between switching events)
- local: real, time in [s] since last switch

Logic: 

     T < T_low and t_since_last_switch > delay:
         switch heating on, remember last switch time
     T > T_high and t_since_last_switch > delay:
         switch heating off, remember last switch time


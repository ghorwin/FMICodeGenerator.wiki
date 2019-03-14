# Description

- input var: real, continuous, T (temperature in K)
- output var: real, continuous, P (heating power in W)
- parameter: real, fixed, P_on (heating power in W)
- parameter: real, fixed, T_low (heating on)
- parameter: real, fixed, T_high (heating off)
- parameter: real, fixed, delay (min time in [s] between switching events)

Logic: 

     T < T_low and t_since_last_switch > delay:
         switch heating on, remember last switch time
     T > T_high and t_since_last_switch > delay:
         switch heating off, remember last switch time


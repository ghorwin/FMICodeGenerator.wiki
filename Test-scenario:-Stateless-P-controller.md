# Generating the FMU

- run `scripts/main.py` to start the generator

## Basic Properties

- enter **P_Control** as model name
- select target directory, for example `/home/<MyUser>/FMUs`
- optionally enter a description

![Basic Properties](screenshots/Test1_BasicProps.png)

## Variables

- specify the following variables

**Name**  | **Unit**  | **Causality** | **Variability**  | **Initial value**
--|---|---|---|--
T  (sensor temperature)| K  | input  | continuous  | 293.15 (exact)
P  (heating power)| W/m3  | output  | continuous  | 0 (calculated)
T_limit (if T below, heating is turned on) | K  | parameter | fixed  | 276.15
k_P | W/m3K | parameter | fixed | 20000

![Variable definitions](screenshots/Test1_Variables.png)

## Generate FMU directory and test-build FMU

- confirm last page of wizard to finish generation

![FMU Generation Log](screenshots/Test1_GenerationSuccess.png)


File: `tests/check/p_control`




Logic:

     P = k_p * T

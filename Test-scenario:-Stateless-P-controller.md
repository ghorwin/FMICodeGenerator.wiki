# Generating the FMU

- run `scripts/main.py` to start the generator

## Basic Properties

- enter **P_Control** as model name
- select target directory, for example `/home/<username>/FMUs`
- optionally enter a description

![Basic Properties](screenshots/Test1_BasicProps.png)

## Variables

- specify the following variables

**Name**  | **Unit**  | **Causality** | **Variability**  | **Initial value**
--|---|---|---|--
T  | K  | input  | continuous  | 293.15 (exact)
P  | W/m3  | output  | continuous  | 0 (calculated)
T_limit | K  | parameter | fixed  | 276.15
k_P | W/m3K | parameter | fixed | 20000

**T** is the sensor temperature, **P** is the heating power, **T_limit** is the temperature threshold below which the heating is turned on.

![Variable definitions](screenshots/Test1_Variables.png)

## Generate FMU directory and test-build FMU

- confirm last page of wizard to finish generation

![FMU Generation Log](screenshots/Test1_GenerationSuccess.png)

You will notice, that **FMIGenerator** did also create a file `/home/<username>/FMUs/P_Control.input`, which is a JSON file holding the input data supplied to the wizard. If you want to run the wizard again, maybe modifying/correcting parameters on the way, the wizard will ask you after entering model name and output path, if the old input data shall be read again.

The directory `/home/<username>/FMUs/P_Control` was created with the source code file `/home/<username>/FMUs/P_Control/src/P_Control.cpp` waiting to be completed with the actual FMU functionality.

## Implement FMU functionality

To implement the FMU source code, you can use Qt Creator and open the project file `/home/<username>/FMUs/P_Control/projects/Qt/P_Control.pro`. This will also give you a convenient way of compiling/debugging your FMU code.

Alternatively, just open up the file `/home/<username>/FMUs/P_Control/src/P_Control.cpp` in your favourite text editor.

### Automatically generated code

At first you will notice a block of C-defines:

```cpp
#define FMI_INPUT_T 1
#define FMI_OUTPUT_P 2
#define FMI_PARA_T_limit 3
#define FMI_PARA_k_P 4
```

Every variable defined in the wizard will get its own unique define that can be used in the code instead of native value references.

Next, you will see the constructor code, where all the variables are initialized. Normally, you need not change anything here. While the values set here can be modified at will, **you must** insert the variables to the respective data maps here. `std::map` will automatically insert values at assignment. Note that parameters are handled just as regular input variables.

```cpp
// initialize input variables and/or parameters
m_realInput[FMI_INPUT_T] = 293.15;
m_realInput[FMI_PARA_T_limit] = 276.15;
m_realInput[FMI_PARA_k_P] = 20000;

// initialize output variables
m_realOutput[FMI_OUTPUT_P] = 0;
```


The actual initialization code (if needed) goes into the function `init()`. In this test case we do not need anything here.
```cpp
void P_Control::init() {
        ...
        // actual initialization code
        ...
}
```

### Implement ModelExchange functionality

The actual P-control code looks like this:

     P = k_p * (T_limit - T)

with an additional check that if T >= T_limit the heating is turned off.

The actual control logic is now implemented for ModelExchange, in the function `updateIfModified()`. The code only gets execute when any of the input variables (including parameters) have changed.
```cpp
// model exchange: implementation of derivative and output update
void P_Control::updateIfModified() {
	if (!m_externalInputVarsModified)
		return;

	// get input variables
	double T = m_realInput[FMI_INPUT_T];
	double T_limit = m_realInput[FMI_PARA_T_limit];
	double k_P = m_realInput[FMI_PARA_k_P];

        // *** own code starts here ***
	double P = 0;
	if (T < T_limit)
		P = k_P*(T_limit - T);

	// output variables
	m_realOutput[FMI_OUTPUT_P] = P;
        // *** own code ends here ***

	// reset externalInputVarsModified flag
	m_externalInputVarsModified = false;
}
```

With that code in place, ModelExchange functionality is already completed. For Co-Simulation, the code is effectively the same, since this simple model does not have a time-dependency (no time integration).

We just remove everything from the function `integrateTo()` and add simply a call to the modelExchange-calculation function.

```cpp
// Co-simulation: time integration
void P_Control::integrateTo(double tCommunicationIntervalEnd) {
	// state of FMU before integration:
	//   m_currentTimePoint = t_IntervalStart;

        // *** own code starts here ***
	updateIfModified(); // re-use modelexchange code
        // *** own code ends here ***

	m_currentTimePoint = tCommunicationIntervalEnd;

	// state of FMU after integration:
	//   m_currentTimePoint = tCommunicationIntervalEnd;
}
```

### Building the FMU

If you work with Qt Creator, the modified code can be compiled directly. If everything works, switch to a console window, change into directory

`/home/<username>/FMUs/P_Control/build/`

and run the script:

`./build.sh`

or on Windows:

`build_VC_x64.bat`

The code should compile without any problems - otherwise fix potential typing errors.

## Deploying the FMU

Next run the deployment script:

`./deploy.sh`

or on Windows:

`deploy.bat`

Now, `P_Control.fmu` has been created.

## Test the FMU with the Compliance Checker

...

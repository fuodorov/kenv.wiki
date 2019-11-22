# The Accelerator class
Create an accelerator.

`class` **kenv.Accelerator**`(start, stop, step)`

***

> Parameters:

* **start** (float) [m] - accelerator start.

* **stop** (float) [m] - accelerator stop.

* **step** (float) [m] - accelerator step.

* **parameter** (numpy.array, after compile) [m] - accelerator array along the longitudinal coordinate (z-axis).

* **Ez_beamline** (dict, after compile) - accelerating modules in the accelerator.

* **Bz_beamline** (dict, after compile) - solenoids in the accelerator.

* **Gz_beamline** (dict, after compile) - quadrupoles in the accelerator.

* **Ez** (function, after compile) [MV/m] - field Ez along the longitudinal coordinate (z-axis)

* **Bz** (function, after compile) [T] - field Bz along the longitudinal coordinate (z-axis)

* **Gz** (function, after compile) [T/m] - field Gz along the longitudinal coordinate (z-axis)

* **dEzdz** (function, after compile) [MV/m^2] - field derivative Ez along the longitudinal coordinate (z-axis)

* **dBzdz** (function, after compile) [T/m] - field derivative Bz along the longitudinal coordinate (z-axis)

* **dGzdz** (function, after compile) [T/m^2] - field derivative Gz along the longitudinal coordinate (z-axis)



> Methods:
* **compile**`()` - builds an accelerator
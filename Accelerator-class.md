# The Accelerator class
Create an accelerator.

`class` **kenv.Accelerator**`(z_start, z_stop, dz)`

***

> Parameters:

* **z_start** (float) [m] - accelerator start.

* **z_stop** (float) [m] - accelerator stop.

* **dz** (float) [m] - accelerator step.

* **z** (numpy.array, after compile) [m] - accelerator array along the longitudinal coordinate (z-axis).

* **Ez_beamline** (dict, after compile) - accelerating modules in the accelerator.

* **Bz_beamline** (dict, after compile) - solenoids in the accelerator.

* **Gz_beamline** (dict, after compile) - quadrupoles in the accelerator.

* **Ez** (function, after compile) [MV/m] - field Ez along the longitudinal coordinate (z-axis).

* **Bz** (function, after compile) [T] - field Bz along the longitudinal coordinate (z-axis).

* **Gz** (function, after compile) [T/m] - field Gz along the longitudinal coordinate (z-axis).

* **dEzdz** (function, after compile) [MV/m^2] - field derivative Ez along the longitudinal coordinate (z-axis).

* **dBzdz** (function, after compile) [T/m] - field derivative Bz along the longitudinal coordinate (z-axis).

* **dGzdz** (function, after compile) [T/m^2] - field derivative Gz along the longitudinal coordinate (z-axis).

* **Dx** (function, after compile) [m] - elements offset (x-axis).

* **Dxp** (function, after compile) [rad] - elements rotation (around y-axis).

* **Dy** (function, after compile) [m] - elements offset (y-axis).

* **Dyp** (function, after compile) [rad] - elements rotation (around x-axis).

> Methods:

* **add_new_solenoid**`(name, z0, max_field, file_name, x, xp, y, yp)` - create a new solenoid.

* **add_new_accel**`(name, z0, max_field, file_name, x, xp, y, yp)` - create a new accelerating module.

* **add_new_quadrupole**`(name, z0, max_field, file_name)` - create a new quadrupole.

* **add_new_corrector_x**`(name, z0, max_field, file_name)` - create a new corrector x-axis.

* **add_new_corrector_y**`(name, z0, max_field, file_name)` - create a new corrector y-axis.

* **delete_solenoid**`(name)` - delete solenoid.

* **delete_accel**`(name)` - delete accelerating module.

* **delete_quadrupole**`(name)` - delete quadrupole.

* **delete_corrector_x**`(name)` - delete corrector x.

* **delete_corrector_y**`(name)` - delete corrector y.

* **compile**`()` - builds an accelerator.

> > Short methods are possible:
* * **add_sol**`(name, z0, max_field, file_name, x, xp, y, yp)` - create a new solenoid.

* * **add_acc**`(name, z0, max_field, file_name, x, xp, y, yp)` - create a new accelerating module.

* * **add_quad**`(name, z0, max_field, file_name)` - create a new quadrupole.

* * **add_corr_x**`(name, z0, max_field, file_name)` - create a new corrector x-axis.

* * **add_corr_y**`(name, z0, max_field, file_name)` - create a new corrector y-axis.

* * **del_sol**`(name)` - delete solenoid.

* * **del_acc**`(name)` - delete accelerating module.

* * **del_quad**`(name)` - delete quadrupole.

* * **del_corr_x**`(name)` - delete corrector x.

* * **del_corr_y**`(name)` - delete corrector y.

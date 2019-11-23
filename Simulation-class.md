# The Simulation class
The `Simulation` class is top-level class in `kenv`. It contains all the simulation data, and has the high-level method `track` that performs the `kenv` cycle.

`class` **kenv.Simulation**`(beam, accelerator)`

Initializes a simulation.

***

> Parameters:

* **beam** (kenv.Beam) - Initial beam.

* **accelerator** (kenv.Accelerator) - accelerator.

* **gamma** (func, after track) - beam gamma factor in the accelerator.

* **envelope_x** (list, after track) [m] - x-axis envelope beam.

* **envelope_y** (list, after track) [m] - y-axis envelope beam.

* **centroid_x** (list, after track) [m] - x-axis trajectory shifted centroid.

* **centroid_y** (list, after track) [m] - y-axis trajectory shifted centroid.

* **larmor_angle** (list, after track) [rad] - Larmor angle centroid.


> Methods:

* **track**`(rtol=1e-6)`

Perform `kenv` simulation.

> >  Parameters:

* * **rtol** (float, optional) - relative accuracy.
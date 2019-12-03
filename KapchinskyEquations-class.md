# The KapchinskyEquations class

`class` **kenv.KapchinskyEquations**`(beam, accelerator)`

Сontains Kapchinsky-Vladimir equations.

***
> Parameters:

* **beam** (kenv.Beam) - Initial beam.

* **accelerator** (kenv.Accelerator) - accelerator.

> Methods:

* **envelope_prime** (z, X) 

* **centroid_prime** (z, X)

> > Parameters:
  * **z** (np.array) - z-axis.
  * **X** (list) - [radius_x, radius_x_prime, radius_y, radius_y_prime, larmor_angle]
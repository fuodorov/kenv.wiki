# The Beam class
It contains all the initial data of the electron beam.

Default creates a zero beam.

`class` **kenv.Beam**`(current=.0e0,
                 energy=.0e0,
                 radius=.0e0,
                 radius_x=.0e0,
                 radius_y=.0e0,
                 angular=.0e0,
                 angular_x=.0e0,
                 angular_y=.0e0,
                 normalized_emittans=.0e0,
                 normalized_emittans_x=.0e0,
                 normalized_emittans_y=.0e0,
                 x=.0e0,
                 y=.0e0,
                 phase=.0e0)`

Initializes the electron beam.

By default creates a zero bunch.

***

> Parameters:

* **current** (float) [A] - initial beam current. 

* **energy** (float) [MeV] - initial beam energy. 

* **radius** (float) [m] - initial beam radius (if round beam).

* **radius_x** (float) [m] - initial beam radius by coordinate x (if elliptical beam).

* **radius_y** (float) [m] - initial beam radius by coordinate y (if elliptical beam).

* **angular** (float) [rad] - initial beam angular (if round beam).

* **angular_x** (float) [rad] - initial beam angular by coordinate x (if elliptical beam).

* **angular_y** (float) [rad] - initial beam angular by coordinate y (if elliptical beam).

* **normalized_emittans** (float) [m*rad] - initial beam normalized_emittans (if round beam).

* **normalized_emittans_x** (float) [m*rad] - initial beam normalized_emittans by coordinate x (if elliptical beam).

* **normalized_emittans_y** (float) [m*rad] - initial beam normalized_emittans by coordinate y (if elliptical beam).

* **x** (float, optional) [m] - shifted centroid.

* **y** (float, optional) [m] - shifted centroid.
     
* **phase** (float, optional) [rad] - initial Larmor angle.            
            
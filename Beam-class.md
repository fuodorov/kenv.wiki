# The Beam class
It contains all the initial data of the electron beam.

Default creates a zero beam.

`class` **kenv.Beam**`(current=.0e0,
                 energy=.0e0,
                 radius=.0e0,
                 radius_x=.0e0,
                 radius_y=.0e0,
                 rp=.0e0,
                 radius_xp=.0e0,
                 radius_yp=.0e0,
                 normalized_emittance=.0e0,
                 normalized_emittance_x=.0e0,
                 normalized_emittance_y=.0e0,
                 x=.0e0,
                 y=.0e0,
                 xp=.0e0,
                 yp=.0e0,
                 larmor_angle=.0e0)`

Initializes the electron beam.

By default creates a zero beam.

***

> Parameters:

* **current** (float) [A] - initial beam current. 

* **energy** (float) [MeV] - initial beam energy. 

* **radius** (float) [m] - initial beam radius (if round beam).

* **radius_x** (float) [m] - initial beam radius by coordinate x (if elliptical beam).

* **radius_y** (float) [m] - initial beam radius by coordinate y (if elliptical beam).

* **rp** (float) [rad] - initial beam angular (if round beam).

* **radius_xp** (float) [rad] - initial beam angular by coordinate x (if elliptical beam).

* **radius_yp** (float) [rad] - initial beam angular by coordinate y (if elliptical beam).

* **normalized_emittance** (float) [m*rad] - initial beam normalized_emittans (if round beam).

* **normalized_emittance_x** (float) [m*rad] - initial beam normalized_emittans by coordinate x (if elliptical beam).

* **normalized_emittance_y** (float) [m*rad] - initial beam normalized_emittans by coordinate y (if elliptical beam).

* **x** (float, optional) [m] - shifted centroid.

* **y** (float, optional) [m] - shifted centroid.

* **xp** (float, optional) [rad] - initial centroid angular by coordinate x.

* **yp** (float, optional) [rad] - initial centroid angular by coordinate y.
     
* **larmor_angle** (float, optional) [rad] - initial Larmor angle.            
            
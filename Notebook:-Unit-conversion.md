## File names 
- `/notebooks/02_unit-conversion.ipynb`
- `/notebooks/01_unit-conversion.py`

## Motivation
CAMS air pollution foreacst data is provided in two different units:
1. single-level pollutants ($PM_{2.5}$, $PM_{10}$) are saved as mass concentrations (MC) in $kg\ m^{-3}$
2. multi-level pollutants ($O_3$, $NO_2$ and $SO_2$ ) are saved as mass mixing ratios (MMR) in kg of gas per kg of air

Air quality observations are mostly reported as mass concentrations, so we need to convert MMR to mass concentrations and check the results.

## Method
For the conversion, we can use equation from https://forum.ecmwf.int/t/convert-mass-mixing-ratio-mmr-to-mass-concentration-or-to-volume-mixing-ratio-vmr/1253 :

$$
MC = MMR \times \frac{p}{RT}
$$

or

$$
MC = MMR \times \rho
$$

where $p (Pa)$, $T (K)$ and $\rho (kg/m^3)$ are ambient pressure, temperature and density, and $R$ is the specific gas constant (for dry air 287.058 $\frac{J}{kgK}$).

Air density is not directly available from the CAMS forecast, but we can get the pressure (p) and temperature (T) to calculate the density of the lowest model level.
Temperature is available on model levels, pressure can be calculated from the surface pressure following [these instruction](https://confluence.ecmwf.int/display/CKB/ERA5%3A+compute+pressure+and+geopotential+on+model+levels%2C+geopotential+height+and+geometric+height):

The model half-level pressure ($p\_half$), illustrated in Figure 2, is given by:

$$
p\_half = a + b \times sp
$$

where $sp \left( sp = e^{lnsp} \right)$ is the surface pressure (and $lnsp$ is its natural logarithm).

The pressure on model levels ($p\_ml$) is given by the mean of the pressures on the model half levels immediately above and below:

$$
p\_ml = \frac{p\_half\_above + p\_half\_below}{2}
$$

We can therefore calculate the pressure on model level 137 as the mean value between the half levels 137 and 136 using this table for the coefficients a and b:

 <img src="https://github.com/ECMWFCode4Earth/vAirify/assets/80361118/2328d5d4-1863-4177-a3e1-c47e86721bfa" alt="image" width="800"/>


Multiplying the MMR with the calculated density should give us mass concentrations in $kg\ m^{-3}$ and we can compare the results of this unit conversion with the those reported at https://myftp.ecmwf.int/files/public/cams/products/cams_global_forecast/surface_concentrations/ as a sanity check.

## Results
- test results are from one random day of forecast data (30-05-12 to 31-05-12), so 8 time steps for each city
- PM2.5 and PM10 (data from single layer already reported as mass concentrations) are identical to reference data -> correct variables and bilinear interpolation!

<img src="https://github.com/user-attachments/files/15510642/CAMS_interpolated_vs_reference_city_data_scatter.pdf" alt="image" width="800"/>


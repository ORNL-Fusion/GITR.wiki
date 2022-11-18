

![Flag-Groupings.png](https://github.com/ORNL-Fusion/GITR/blob/main/images/Flag-Groupings.png)

# Operators

## USE_IONIZATION = 0;

Value options \
0: Ionization and recombination are turned off. \
1: Ionization and recombination are turned on. 

If ionization and recombination are turned on, GITR expects reaction coefficients. The most common input file for this is a NetCDF file containing coefficients from ADAS. Here is an example segment to achieve this in your `gitrInput.cfg` file. This segment should fall into the `impurityParticleSource` section. 

```
    ionization =
    {
        fileString = "ADAS_Rates_W.nc";
        TempGridString = "n_Temperatures_Ionize";
        DensGridString = "n_Densities_Ionize";
        nChargeStateString = "n_ChargeStates_Ionize";
        TempGridVarName = "gridTemperature_Ionization";
        DensGridVarName = "gridDensity_Ionization";
        CoeffVarName = "IonizationRateCoeff";
    };

    recombination =
    {
        fileString = "ADAS_Rates_W.nc";
        TempGridString = "n_Temperatures_Recombine";
        DensGridString = "n_Densities_Recombine";
        nChargeStateString = "n_ChargeStates_Recombine";
        TempGridVarName = "gridTemperature_Recombination";
        DensGridVarName = "gridDensity_Recombination";
        CoeffVarName = "RecombinationRateCoeff";
    };
```

## USEPERPDIFFUSION = 0;

Value options \
0: Anomalous perpendicular diffusion is turned off. \
1: Anomalous perpendicular diffusion is turned on. 

If anomalous perpendicular diffusion is turned on, GITR expects an anomalous perpendicular diffusion coefficient in `gitrInput.cfg`. The diffusion segment belongs inside the `backgroundPlasmaProfiles` section and utilizes the `profiles.nc` file. 

```
    Diffusion = 
        {    
        Dperp = 0.3;
        fileString = "profiles.nc";
        gridNrString = "nR";
        gridNzString = "nZ";
        gridRString = "r";
        gridZString = "z";
        variableString = "ni";
        };
```

# Geometry

# Vector Field Interpolators

# File IO

# Monte Carlo 
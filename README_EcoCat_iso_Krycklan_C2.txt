EcoCat-iso simulation dataset: Krycklan C2 catchment (2003–2023)
================================================================

1. Dataset overview

EcoCat-iso is a semi-distributed, isotope-enabled ecohydrological model
that integrates snowpack dynamics, vegetation-mediated water partitioning,
subsurface hydrological connectivity and water age tracking. It was applied
to the 0.12 km² forested Krycklan C2 (Västrabäcken) catchment in northern
Sweden, with hydrologically connected upland soils, riparian peatlands and
groundwater stores.

The model was constrained using observations of snow water equivalent (SWE),
streamflow and stream water stable isotopes (δ²H). The dataset contains daily
outputs from the 20 retained parameter sets for the isotope-constrained
simulations, from 1 January 2003 to 31 December 2023 (7,670 days), excluding
the five-year model warm-up period.

Associated manuscript:
Jiang, C., Soulsby, C., Laudon, H., Birkel, C., and Tetzlaff, D.
Using isotope-enabled modelling to constrain long-term water partitioning
and runoff processes in boreal forest landscapes with riparian peatlands.

The selected variables support the analyses of water balance partitioning,
snow accumulation and depletion, groundwater and riparian runoff pathways,
and seasonal and multi-year hydrological memory presented in the manuscript.
The individual ensemble outputs also allow users to assess parameter-related
variability and calculate their own ensemble statistics.

2. Files and data structure

EcoCat_iso_Krycklan_C2_daily_2003_2023.xlsx
  Daily_mean: daily precipitation, potential evapotranspiration (PET) and
              means of the simulation outputs across the selected ensemble.
  Ensemble_members: daily precipitation, PET and individual simulation
                    outputs for all 20 retained parameter sets.

EcoCat_iso_Krycklan_C2_daily_2003_2023.csv
  Optional machine-readable equivalent of Ensemble_members, retaining the
  original numeric text and missing-value markers.

Date is in YYYY-MM-DD format. A suffix such as _1 or .1 identifies ensemble
member 1; suffixes 1–20 identify the retained parameter sets. Precipitation
and PET are common inputs, so they are not repeated for each member.
No additional observational time series are included. Missing values are
represented by NA or the original missing-value markers in the CSV.

3. Variable definitions and units

Variable                  Unit          Description
---------------------------------------------------------------------------
Date                      YYYY-MM-DD    Calendar date
P                         mm/day        Daily precipitation input
PET                       mm/day        Potential evapotranspiration
streamflow                mm/day        Routed streamflow at the outlet
streamCQ_D                ‰             Stream water δ²H
Wice                      mm            Ice content of the snowpack (water equivalent)
Wliq                      mm            Liquid water content of the snowpack
SWE                       mm            Snow water equivalent (Wice + Wliq)
STO                       mm            Upland soil water storage
GW                        mm            Groundwater storage
RZ                        mm            Riparian-zone water storage
Baseflow                  mm/day        Groundwater contribution to streamflow
RZ_Stream                 mm/day        Riparian subsurface discharge
Ei                        mm/day        Canopy interception evaporation
Es                        mm/day        Upland soil evaporation
E_Rip                     mm/day        Riparian-zone evaporation
Tr                        mm/day        Transpiration
Esnow                     mm/day        Total snow sublimation (ground and canopy)
ET                        mm/day        Total evapotranspiration, or original model ET*
ageSoil                   days          Mean age of upland soil water
ageGW                     days          Mean age of groundwater
ageRZ                     days          Mean age of riparian-zone water
ageSnow                   days          Mean age of snowpack water
ageQ                      days          Mean age of stream water
ageQgw                    days          Mean age of groundwater baseflow
ageRZ_Stream              days          Mean age of riparian subsurface discharge
ageTr                     days          Mean age of transpired water

Additional source variables may be included when used to calculate Esnow:
  Snow_sub_ground or SnowSublimation: ground snow sublimation (mm/day).
  Snow_sub_canopy, CanopySnowSublimation or sIntE_mm:
    canopy snow sublimation (mm/day).
  Ql_snow: original snowpack latent heat flux (native model energy units).

4. Derived quantities and usage notes

SWE = Wice + Wliq
Esnow = ground snow sublimation + canopy snow sublimation
ET (as defined in the manuscript) = Ei + Es + E_Rip + Tr + Esnow

When a direct ground snow sublimation output is unavailable, the plotting
and export code uses max(0, -Ql_snow / 2.80) in mm/day. The approximation
assumes a daily latent heat flux in MJ/m²/day and the original negative
sign convention for sublimation.

* If the original ET differs from the manuscript-defined component sum,
  ET retains the original model output and ET_paper contains the calculated
  total including snow sublimation. Use ET_paper for manuscript water balance
  analyses when that column exists.

Two additional quantities in Daily_mean are calculated within each member
before averaging:
  Es_total = Es + E_Rip (mm/day)
  Subsurface_storage = STO + GW + RZ (mm)

The daily means are computed across available valid ensemble members.
Negative water age values are excluded from the calculated means, but
retained in individual member outputs. Water ages may be undefined when
the corresponding storage or flux is absent. The age values describe means
within stores or within outgoing fluxes, not full age distributions.

Units and spatial scaling follow the original model outputs. The CSV is
recommended for analyses requiring the full original numerical precision.
The daily means are a convenient overview; manuscript-specific monthly or
seasonal analyses and uncertainty ranges should be calculated from the
individual member series.

5. Data sources and contact

P and PET are extracted from the model's daily meteorological forcing.
Precipitation is based on Krycklan weather station observations, and PET was
estimated using the FAO-56 Penman–Monteith method. The associated manuscript
describes the forcing and observational data sources and model calibration.

Contact: Cong Jiang, Leibniz Institute of Freshwater Ecology and Inland
Fisheries (IGB), Berlin, Germany (cong.jiang@igb-berlin.de).

Please cite the associated manuscript and the Zenodo dataset record when
using these data.

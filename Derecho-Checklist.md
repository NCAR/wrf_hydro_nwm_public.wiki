[Derecho](https://arc.ucar.edu/knowledge_base/131596384 "Derecho") is the upcoming HPC cluster and there will need to be changes to WRF-Hydro to prepare for optimal performance.
[Gust](https://arc.ucar.edu/knowledge_base/98926612 "Gust Wiki"), a small test system designed to prototype Derecho, can be used for testing.

## Improvements
### Performance
- [X] Use more MPI Collectives for better performance
- [ ] Look into adding Do Concurrent: are overland routing sections good candidates for this?

### Reduce number of files for file system
- [ ] Reduce Number of Input Files
  - Possibly Related issues
    - [#504](/NCAR/wrf_hydro_nwm_public/issues/504) Allow for forcing files with multiple time steps per file

| Method for reducing amount of input files  | Pros | Cons |
|--------------------------------------------|------|------|
| Add hourly time dimension in restart files |      |      |


- [ ] Reduce Number of Output Files
  - Possibly Related issues
    - [#481](/NCAR/wrf_hydro_nwm_public/issues/481) Add infrastructure to support flexibility for hydro output frequencies
    - [#103](/NCAR/wrf_hydro_nwm_public/issues/103) Add separate rtout frequency to hydro.namelist options
    - [#229](/NCAR/wrf_hydro_nwm_public/issues/229) Expand restart frequency options beyond hourly and monthly
    - [#301](/NCAR/wrf_hydro_nwm_public/issues/301) LDASOUT at init time
    - [#448](/NCAR/wrf_hydro_nwm_public/issues/448) Time dimensions should be associated with relevant variables in point output files
    - [#627](/NCAR/wrf_hydro_nwm_public/issues/627) Restart runs: internal times in CHANOBS and CHRTOUT_DOMAIN files are incorrect

| Method for reducing amount of output files | Pros | Cons |
|--------------------------------------------|------|------|
| Add hourly time dimension in output files  |      |      |



## Bugs
- [ ] with Cray compiler `-O3` breaks wrf-hydro

## Wishlist
- [ ] eliminate warnings from Cray compiler

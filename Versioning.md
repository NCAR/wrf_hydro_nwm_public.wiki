This is an example of starting a NWM branch. 
Notes:
1. Real semantic versioning numbers are only used for WRF-Hydro version numbers.
2. The NWM version branch (here v5.1.x) always merges into master.
3. Between the start of the NWM version branch and the start of the production run, no major file/namelist changes are allowed on master branch (which should increase the second digit in semantic versioning), these must be held on a feature branch (or branches) until the branch reaches production.


| Time \ Branch  | v5.1.x ->  | master | 
|----------------|---------|--------|
| Hand-off to OWP| __code_version__= <br> v5.1.0-alpha1 <br> ... <br> v5.1.0-alphaN <br> __nwm_version__ = <br> v2.0 | __code_version__= <br> v5.1.0-alpha1+dev <br> ... <br> v5.1.0-alphaN+dev <br> __nwm_version__ = <br> none |
| Start para run |  __code_version__= <br> v5.1.0-beta1 <br> ... <br> v5.1.0-betaN <br> __nwm_version__ = <br> v2.0 | __code_version__= <br> v5.1.0-beta1+dev <br> ... <br> v5.1.0-betaN+dev <br> __nwm_version__ = <br> none |
| Start prod run |  __code_version__= <br> v5.1.0 <br> ... <br> v5.1.N <br> __nwm_version__ = <br> v2.0 | __code_version__= <br> v5.1.N+dev <br> ... <br> v5.1.N+dev <br> __nwm_version__ = <br> none |
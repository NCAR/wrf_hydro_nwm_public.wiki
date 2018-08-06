This is an example of starting a NWM branch. 
Notes:
1. Real semantic versioning numbers are only used for WRF-Hydro version numbers.
1. The NWM version branch (here v5.1.x) always merges into master.
1. Between the start of the NWM version branch and the start of the production run, no major file/namelist changes are allowed on master branch (which should increase the second digit in semantic versioning), these must be held on a feature branch (or branches) until the branch reaches production. When the NWM branch reaches production, we can reasonably expect no more major changes to the version.
1. In the future, NWM releases and community releases should correspond, so this branch name will likely indicate a much later version than it is in this iteration.
1. __Code and file changes__ increment the alpha and beta version. Please do not change the files without the associated changes to the nwm_version file in the repo.

| Time\Branch  | v5.1.x       ->  | master | 
|----------------|---------|--------|
| Hand-off to OWP| __code_version__= <br>v5.1.0-alpha1 ... v5.1.0-alphaN <br> __nwm_version__ = v2.0 | __code_version__=<br> v5.1.0-alpha1+dev ... v5.1.0-alphaN+dev <br> __nwm_version__ = none |
| Start para run |  __code_version__=<br> v5.1.0-beta1 ... v5.1.0-betaN <br> __nwm_version__ = v2.0 | __code_version__=<br> v5.1.0-beta1+dev ... v5.1.0-betaN+dev <br> __nwm_version__ = none |
| Start prod run = tag |  __code_version__= v5.1.0 <br> __nwm_version__ = v2.0 | __code_version__= v5.1.0+dev  <br> __nwm_version__ = none |
|  |   | __code_version__=<br> v5.1.1+dev ... v5.M.N+dev <br> __nwm_version__ = none |
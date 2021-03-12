These are acceptable values to use when setting the "type" option within the [Job] section of a config file:

For requesting optimizations (see also AaronTools.theory.job_types.OptimizationJob)
* opt or optimize - optimize structure to a minimum
* optimize.ts - optimize structure to a first-order saddle-point
* optimize.constrained - perform a constrained optimization, uses the constraints defined in the [Geometry] section
* optimize.changed - relaxes only the portions of the structure changed using [Substitution] and [Mapping] specifications

For requesting frequencies (see also AaronTools.theory.job_types.FrequencyJob)
* freq or frequencies - frequency job

For requesting single points (see also AaronTools.theory.job_types.SinglPointJob)
* SP or single-point - single point job

For requesting conformer generation (see also AaronTools.theory.job_types.ConformerJob)
* conformers - generate conformers for the structure
* conformers.constrained - generate conformers for the structure, but impose constraints while doing so (uses constraints from [Geometry] section)

For requesting a force job (Gaussian) or gradient job (Psi4/Orca) (see also AaronTools.theory.job_types.ForceJob)
* force or gradient - a force/gradient job
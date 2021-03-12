These are acceptable values to use when setting the "type" option within the [Job] section of a config file
* opt or optimize - optimize structure to a minimum
* optimize.ts - optimize structure to a first-order saddle-point
* optimize.constrained - perform a constrained optimization, uses the constraints defined in the [Geometry] section
* optimize.changed - relaxes only the portions of the structure changed using [Substitution] and [Mapping] specifications
* freq or frequencies - frequency job
* SP or single-point - single point job
* conformers - generate conformers for the structure
* conformers.constrained - generate conformers for the structure, but impose constraints while doing so (uses constraints from [Geometry] section)
* force or gradient - a force/gradient job
## Semantic Versioning

This is specified in detail on the [Semantic Versioning website](http://semver.org/).

The summary is quoted here for convenience:

> Given a version number MAJOR.MINOR.PATCH, increment the:

> - MAJOR version when you make incompatible API changes,
> - MINOR version when you add functionality in a backwards-compatible manner, and
> - PATCH version when you make backwards-compatible bug fixes.

> Additional labels for pre-release and build metadata are available as extensions to the MAJOR.MINOR.PATCH format.

Generally speaking, our projects use Semantic Versioning unless stated otherwise.

## Shifted Semantic Versioning

The marketing material and familiar nomenclature for some of our projects actually includes a chief version number. For example: "BIC v2", "Forms v3", etc.

In these cases, it would be confusing to make an incompatible API change and have to either:
- change the name of the project (e.g. "Forms v4"), or
- version the project with no relation to its name (e.g. "Forms v3: 4.0.1")

For these cases, we take the `MAJOR`.`MINOR`.`PATCH` from Semantic Versioning (above), and "shift" it to the right to make room for the "chief" number: `CHIEF`.`MAJOR`.`MINOR`. A revised summary of the roles of each part of the version number is:

- CHIEF version: in the name of the project, almost never changes
- MAJOR version: incremented when you make **incompatible** API changes
- MINOR version: takes the role of both MINOR and PATCH from Semantic Versioning
    - incremented when you add functionality in a **backwards-compatible** manner
    - incremented when you make **backwards-compatible** bug fixes

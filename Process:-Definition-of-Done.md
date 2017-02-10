For each individual body of work (e.g. bug-fix, new feature, etc), we have established criteria that must be met before we consider it "done"

For convenience, this list is provided in an easy-to-copy-paste Markdown format, below:

```txt
### Definition of Done

-   [ ] Code is linted
-   [ ] Note added to the release notes
-   [ ] User docs up to date
-   [ ] Developer docs up to date
-   [ ] Docs passed spellcheck
-   [ ] Code review done
-   [ ] Feature branch merged and deleted
-   [ ] Code has passing tests
-   [ ] Example implementation up to date
-   [ ] Acceptance criteria met
-   [ ] Clearly identified as MAJOR / MINOR / PATCH
```

## Details

-   Code is linted (e.g. [ESLint](/blinkmobile/docs/wiki/Code-Style:-JavaScript#eslint))

Linting code helps us avoid common mistakes and anti-patterns

-   Code has passing tests

Tests help us develop with confidence and avoid future regressions

-   User docs up to date
-   Developer docs up to date
-   Docs passed spellcheck
-   Example implementation up to date

Documentation and examples help maintainers and users of our projects

-   Code review done

Code reviews help us share knowledge throughout the team, improve our "bus factor", and improve quality

-   Acceptance criteria met

Acceptance criteria ensure that our work meets business objectives, adds value

-   Feature branch merged and deleted
-   Note added to the release notes ([CHANGELOG.md](http://keepachangelog.com) under `## Unreleased`)
-   Clearly identified as MAJOR (e.g. `**BREAKING**`) / MINOR (e.g. `### Added`) / PATCH (e.g. `### Fixed`)

This helps us maintain a clear human-readable history of activity on a project
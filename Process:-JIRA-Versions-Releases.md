## JIRA: Versions and Releases


### Issues, New Version and the "next" Version

1. JIRA: Projects (top-nav) -> the desired project

2. JIRA: Agile sidebar -> Releases

3. JIRA: "next" Version -> Warnings, inspect and understand

4. JIRA: "next" Version -> Issues Done, inspect Issue types

    - if breaking changes, then this is a (n+1).0.0 Version release

    - otherwise, if all Bugs, then this will be an x.x.(n+1) Version release

    - otherwise (new features), then this should be an x.(n+1).0 Version release

5. JIRA: Agile sidebar -> Releases -> Manage Versions

6. JIRA: Versions, rename "next" Version to x.x.x (per above)

    - update your local working copy (`git pull`, etc) now!

    - this will help ensure JIRA reflects what is in your Git local copy

7. JIRA: Versions, make a new Version called "next"

8. JIRA: Versions, Release the x.x.x Version, setting Release Date to today,
  and Moving the Unresolved Issues to the "next" version

Now there's a new "x.x.x" Version, and it only has Resolved Issues. Any Unresolved Issues have been bumped to the "next" Version.


### Change Log

1. JIRA: Projects (top-nav) -> the desired project

2. JIRA: Agile sidebar -> Releases -> (status: Released) -> vx.x.x

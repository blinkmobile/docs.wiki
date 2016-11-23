# Suggestions: Containers


## Configuration and Environments

-   consider adopting some (or all) ideas from [The Autopilot Pattern](http://autopilotpattern.io/)

    -   especially if you are already using [consul](https://github.com/hashicorp/consul) or [etcd](https://github.com/coreos/etcd) for configuration management


## Images and Revisions

-   to assist those times when a human needs to browse the list of available revisions:

    - use [SemVer](http://semver.org/) for revisions with an associated SemVer `git` tag and/or release notes

    - consider something like "BRANCH-TIMESTAMP-COMMIT" for unreleased experimental revisions

-   it is common practice to have multiple revision tags pointing to the same version of a container image

    - e.g. revisions "2", "2.4", and "2.4.5" all point to the same one so that consumers can indicate their risk appetite


## Processes and Process Management

-   avoid concurrent processes within the one container

    -   run multiple containers instead if you need to make better use of system resources

-   process launchers like [forever](https://github.com/foreverjs/forever) or [pm2](https://github.com/Unitech/pm2) aren't necessary within your container

    -   keeping your process alive is not the container's job, it's the outer container engine's job

    -   process launchers can also interfere with the container engine's ability to stop a container

-   ensure that your process (eventually) honours signals from the container engine

    -   especially if you are [trapping signals to customise behaviour](https://medium.com/@gchudnov/trapping-signals-in-docker-containers-7a57fdda7d86)
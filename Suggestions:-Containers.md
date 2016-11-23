# Suggestions: Containers


## Images and Revisions

-   to help list revisions in order, use a [monotonic increasing](https://en.wiktionary.org/wiki/monotonic_increasing) value like a timestamp, or use [SemVer](http://semver.org/)

    -   if you use a hash, then it'll be that much harder for a human to browse the revisions list


## Processes and Process Management

-   avoid concurrent processes within the one container

    -   run multiple containers instead if you need to make better use of system resources

-   process launchers like [forever](https://github.com/foreverjs/forever) or [pm2](https://github.com/Unitech/pm2) aren't necessary within your container

    -   keeping your process alive is not the container's job, it's the outer container engine's job

    -   process launchers can also interfere with the container engine's ability to stop a container

-   ensure that your process (eventually) honours signals from the container engine

    -   especially if you are [trapping signals to customise behaviour](https://medium.com/@gchudnov/trapping-signals-in-docker-containers-7a57fdda7d86)
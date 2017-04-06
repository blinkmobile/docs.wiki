## Git


### Cloning, URLs, and Authentication

-   to obtain a local copy of the files in a repository, we "clone" it

-   cloning a repository requires a remote URL, and may require authentication

-   remote URLs are often either HTTPS (e.g. `https://...`), which we find useful for public, unauthenticated repositories, especially where the user does not need write access

-   for private or protected repositories, or where a user will need write access, we recommend using the SSH remote URL (e.g. `git@...` or `ssh://git@...`), which will authenticate using your [SSH](/blinkmobile/docs/wiki/Developer-Tools:-SSH) identity by default


### Education and Training

-   [CodeSchool: Try Git](https://www.codeschool.com/courses/try-git)

-   [EggHead.io: Practical Git for Everyday Professional Use](https://egghead.io/courses/practical-git-for-everyday-professional-use)


## Git Clients

-   [git](https://git-scm.com/)

    -   official CLI

    -   all platforms, open-source

-   [Atlassian SourceTree](https://www.sourcetreeapp.com/)

    -   Windows and macOS

    -   has [Git Flow](/blinkmobile/docs/wiki/Process:-Git-Flow) features

-   [GitKraken](https://www.gitkraken.com/)

    -   Windows, macOS, and Linux (by virtue of [Electron](https://electron.atom.io/))

    -   handy [Bitbucket](https://bitbucket.org/), [GitHub](https://github.com/), and [GitLab](https://about.gitlab.com/) integration

-   [GitUp](http://gitup.co/)

    -   macOS, open-source

    -   fast, and makes the rebase operation more accessible and safe


## Git Hosting

-   [Atlassian Bitbucket](https://bitbucket.org/)

    -   free public and (limited) private repositories

    -   private repositories, and [Bitbucket Server](https://www.atlassian.com/software/bitbucket/server) commercially available 

-   [GitHub](https://github.com/)

    -   free public private repositories

    -   private repositories, and [GitHub Enterprise](https://enterprise.github.com/) commercially available

-   [GitLab](https://about.gitlab.com/)

    -   free public and private repositories

    -   free and commercial solutions available depending on hosting / support requirements


### SSH Authentication

-   see upstream documentation for registering the public part of your SSH identity with your Git Hosting provider

    -   [Atlassian Bitbucket: Add an SSH Key to an account](https://confluence.atlassian.com/bitbucket/add-an-ssh-key-to-an-account-302811853.html)

    -   [GitHub: Adding a new SSH key to your GitHub account](https://help.github.com/articles/adding-a-new-ssh-key-to-your-github-account/)

    -   [GitLab: SSH](https://docs.gitlab.com/ce/ssh/README.html)


## Troubleshooting

-   for SSH remote URLs, see [our general SSH troubleshooting tips](/blinkmobile/docs/wiki/Developer-Tools:-SSH)
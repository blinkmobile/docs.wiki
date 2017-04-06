## SSH Tips

-   see upstream documentation for creating a new SSH identity file

    -   [Atlassian Bitbucket Server: Creating SSH keys](https://confluence.atlassian.com/bitbucketserver/creating-ssh-keys-776639788.html)

    -   [GitHub: Generating a new SSH key and adding it to the ssh-agent](https://help.github.com/articles/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent/)

    -   [GitLab: SSH](https://docs.gitlab.com/ce/ssh/README.html)


-   you can customise `~/.ssh/config` with useful settings

    -   it is especially useful for defining convenient host aliases, and mapping identity files to hosts

    -   see [Simplify Your Life With an SSH Config File](http://nerderati.com/2011/03/17/simplify-your-life-with-an-ssh-config-file/)

    -   see [@jokeyrhyme's example SSH config](https://github.com/jokeyrhyme/dotfiles/blob/master/config/ssh)


## SSH Clients

-   [DropBear](https://matt.ucc.asn.au/dropbear/dropbear.html)

    -   every platform except Windows

    -   SSH implementation favoured by [busybox](https://busybox.net/)

-   [OpenSSH](https://www.openssh.com/)

    -   every platform except Windows

    -   pre-installed on macOS and many Linux distributions

-   [Putty](http://www.putty.org/)

    -   Windows


## Troubleshooting

-   review error messages carefully to see if they refer to specific identity files

-   ensure that expected / configured identity files exist, and have the correct permissions

-   ensure that the remote `~/.ssh/authorized_keys` for a remote user includes the public key from your selected identity file, and that you are attempting to authenticate as that same remote user


## See Also

-   [DigitalOcean: SSH Essentials: Working with SSH Servers, Clients, and Keys](https://www.digitalocean.com/community/tutorials/ssh-essentials-working-with-ssh-servers-clients-and-keys)

-   [tmux](https://tmux.github.io/)

    -   use a `tmux` session on the remote, so your work will not be interrupted by a network fault

    -   see [EggHead.io course: Wrangle your terminal with tmux](https://egghead.io/courses/wrangle-your-terminal-with-tmux)


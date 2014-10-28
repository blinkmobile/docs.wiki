## Prerequisites

- [Git](http://git-scm.com/) and [GNU Privacy Guard 2.x](https://www.gnupg.org/)

    - OS X [Homebrew](brew.sh) users can `brew install git gnupg2`

    - `git config --global gpg.program gpg2`

- verified account at [Keybase](https://keybase.io/)

    - you and your team members should be "[tracking](https://keybase.io/docs/tracking)" each other

    - install the [CLI](https://keybase.io/docs/command_line) utility and authenticate (populates your local GPG keystore)

## Tips

- you can find your GPG identity with `gpg2 --list-secret-keys | grep sec`

    - your identity will be in the output "sec 4096R/{IDENTITY} yyyy-mm-dd"

- set Git's default signing identity: `git config --global user.signingkey IDENTITY`

## Creating a Signed Tag

1. delete any local and remote tags matching the tag you want to use (if any)

2. `eval $(gpg-agent --daemon)` to start the GPG Agent convenience process (facilitates entry of secrets)

    - you could add this to your shell init script for increased convenience

3. `git tag -s {TAG} {COMMIT} -m {MESSAGE}` where you might just use the tag as the message

    - use  your Keybase password when prompted for your GPG secret

4. `git push && git push --tags`

- when sharing this with your team members, tell them the tag's commit hash and your Keybase username

## Verifying a Signed Tag

1. make sure you have imported your team members' public keys: `keybase track -l {USERNAME}`

2. `git tag -v {TAG}`

3. confirm that the commit hash and the signature are as expected

    - if you have not explicitly trusted the signature, then you may receive a warning about this

## Further Reading

- http://git-scm.com/docs/git-tag
- http://mikegerwitz.com/papers/git-horror-story
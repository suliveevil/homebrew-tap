# suliveevil/homebrew-tap

Homebrew tap for [Kaname](https://github.com/suliveevil/kaname) — context-aware keyboard
shortcut hints and search for the active macOS app.

```sh
brew tap suliveevil/tap
brew trust --cask suliveevil/tap/kaname
brew install --cask kaname
```

Requires macOS 14 or later on Apple Silicon. Kaname is signed with a local certificate and is
not notarized by Apple, so macOS blocks its first launch: approve it once in
**System Settings → Privacy & Security** ("Open Anyway"), or strip the attribute with
`xattr -dr com.apple.quarantine /Applications/Kaname.app`. Homebrew 7 removed `--no-quarantine`,
and every `brew upgrade` downloads a copy that is quarantined again.

## Trusting the tap

Homebrew 7 refuses to load a formula, cask or command from a non-official tap until you trust it,
so `brew install --cask kaname` after a plain `brew tap` stops with:

```
Refusing to load cask suliveevil/tap/kaname from untrusted tap suliveevil/tap.
Run `brew trust --cask suliveevil/tap/kaname` or `brew trust suliveevil/tap` to trust it.
```

Trust this cask alone, or the whole tap — tap first, because a trust target is resolved against
the taps you have installed:

```sh
brew trust --cask suliveevil/tap/kaname   # this cask only
brew trust suliveevil/tap                 # every formula, cask and command in the tap
```

Installing by fully qualified name trusts the cask in the same command, which is the shortest
path on a fresh machine:

```sh
brew install --cask suliveevil/tap/kaname
```

Inspect and revoke:

```sh
brew trust                                # list the trusted taps, formulae, casks and commands
brew trust --json=v1                      # the same list as JSON
brew untrust --cask suliveevil/tap/kaname # stop trusting this cask
brew untrust suliveevil/tap               # stop trusting the whole tap
```

Entries live in `$XDG_CONFIG_HOME/homebrew/trust.json` when that variable is set and in
`~/.homebrew/trust.json` otherwise. `HOMEBREW_NO_REQUIRE_TAP_TRUST` switches the requirement off
entirely; Homebrew marks it deprecated and says it will be removed, so trust the cask instead.

## Updating the cask

`Casks/kaname.rb` is rendered by `scripts/publish_release.sh` in the main
[kaname](https://github.com/suliveevil/kaname) repository from `Distribution/kaname.rb`; do not
edit the version or sha256 here by hand. The cask is pushed only after the matching DMG and its
`.sha256` are attached to the GitHub release — pushing it earlier makes every install a 404. See
`docs/en/RELEASING.md` in that repository for the sequence and the
`brew audit --cask --strict suliveevil/tap/kaname` check.

# Homebrew tap for thrillmade's tools

On a Mac:

```bash
brew install thrillmade/tap/logmind
```

[logmind](https://logmind.dev) is a small command-line tool that keeps the reasons behind a project's changes. [Its README](https://github.com/thrillmade/logmind#readme) has the first steps, and what to do if you already have 1.x.

## What moved

- **clud-bug** installs with npm now. If you got it here, run `brew uninstall clud-bug`, then follow [its README](https://github.com/thrillmade/clud-bug#readme). The copy that was here stopped at 0.6.34.
- **skdd** installed logmind and clud-bug together, and it's gone. If you have it, run `brew uninstall skdd clud-bug`, then install the 2 tools one by one.
- **thrillmade/logmind**, the older tap, stopped at logmind 0.6.16. To move over, run `brew uninstall thrillmade/logmind/logmind` and `brew untap thrillmade/logmind`, then the command at the top. If Homebrew says logmind is already installed, run `brew reinstall thrillmade/tap/logmind`.

## Updating the cask

Each logmind release opens a pull request here with the new `Casks/logmind.rb`. Merge it, and Homebrew has the new version. Don't edit that file by hand: the next release writes over it.

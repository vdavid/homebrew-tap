# David's Homebrew tap

Command-line tools from [Cmdr](https://getcmdr.com)'s own libraries:

- **[smb2](https://github.com/vdavid/smb2)**: list, stat, move, and delete files on an SMB share without mounting it.
- **[mtp-rs](https://github.com/vdavid/mtp-rs)**: transfer files to and from phones and other MTP devices.

```sh
brew install vdavid/tap/smb2
brew install vdavid/tap/mtp-rs
```

## Cmdr moved to Homebrew's main catalog

Cmdr itself now installs with a plain `brew install --cask cmdr`. If you installed it from this tap, your next
`brew update` moves it over by itself, and the old `brew install --cask vdavid/tap/cmdr` still works.

Thanks to everyone who starred, watched, and forked the repo to get it there!

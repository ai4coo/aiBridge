# Code signing policy

## macOS

`aiBridge.app` in the `.dmg` has an ad-hoc signature: it shows that the app was not changed after it was built, but it
names no developer, and Apple has not notarized it. So macOS shows a warning the first time you open it. To open it,
see [First open on a Mac](README.md#first-open-on-a-mac). Check the `.dmg` against `SHA256SUMS` (below) before you open
it. To see the signature after you copy the app to Applications:

```
codesign -dv --verbose=2 /Applications/aiBridge.app
```

It says `Signature=adhoc`.

## Windows

The setup (`.msi`, inside the `.zip`) and the programs it installs (`mcp-bridge.exe`, `aiBridge.exe`) are not code-signed yet, so Windows SmartScreen
may ask you to confirm the first start. Check the zip against `SHA256SUMS` (below) before you unzip it.

## Linux

The `.deb` file is not signed. Check it against `SHA256SUMS` (below).

## How a release is made

- Builds are made by the project owner from the project's private source and put on the
  [Releases page](https://github.com/ai4coo/aiBridge/releases).
- Every release is approved by the project owner before it is published.
- Each release has a `SHA256SUMS` file. To check a download, put it in the same folder as `SHA256SUMS` and run
  `sha256sum -c SHA256SUMS --ignore-missing` (Linux) or `shasum -a 256 -c SHA256SUMS --ignore-missing` (Mac). On
  Windows, run `Get-FileHash <file>` in PowerShell and compare the hash with the file's line in `SHA256SUMS`.

## Roles

The project owner is the only author, reviewer and approver.

## Privacy

See [PRIVACY.md](PRIVACY.md): aiBridge sends no information about you to the author or anyone else.

## Reporting a problem

If you think a release file is wrong or malicious, open an issue at https://github.com/ai4coo/aiBridge/issues.

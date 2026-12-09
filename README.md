# TFTAcademy RS releases

Signed Windows builds of TFTAcademy RS, an unofficial desktop client for TFTAcademy's
Teamfight Tactics guides, tier lists and tools. It is a personal project and is not made,
endorsed or supported by TFTAcademy or Riot Games.

Installed copies check this page for new releases and update themselves. Each release has
two files:

- `tftacademy-rs.exe`: the program.
- `tftacademy-rs.exe.sig`: an Ed25519 signature over the program and its version. The app
  checks it against the public key it was built with and refuses an update that does not
  match.

Release signing public key:

```
21f2a0605c2b3225e5b21a20dafe46f0f55d3313cbc51d4feba27ad697a4d2e9
```

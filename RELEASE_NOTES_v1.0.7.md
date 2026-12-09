# SCS Mod Manager 1.0.7

This update improves how SCS Mod Manager reads installed game archives and mods.

- Recognizes supported AEM packages and reads selected files through SXC.
- Recovers more usable file paths from partially indexed HashFS archives and
  validates the recovered addresses against the package.
- Corrects size handling for supported HashFS v2 entries and reads supported
  packed textures in Diagnostics.
- Improves ZIP name and integrity checks and handling of supported SII/SUI
  definition encodings.
- Sort installed mods by their file or folder name in List and Tiles.

Coverage depends on the package and its available entries. Unreadable sources and
unresolved paths remain visible in Diagnostics. The readers work offline.

Existing stable installations can use **Update and restart**. For a fresh
installation, extract the portable ZIP and open `SCSModManager.exe`.

The separate `UniversalSCSExtractor-source.tar.gz` release asset contains the
matching source, build instructions and license notices for the bundled
path-listing helper.

Its SHA-256 is
`ae4d5656b6de19fdd6b6277a1c476643d1e6f7ac99975c601f7171713a1aa212`.

# SCS Mod Manager v1.0.6

## Game Settings Editor

- Supports the inspected ETS2/ATS 1.62 definition structure while retaining 1.61
  support. Semantic SII/SUI comparison distinguishes meaningful definition changes
  from formatting and ordering differences.
- Shows potentially outdated active-mod definitions and their source evidence.
  Protected, unreadable or unsupported sources remain an explicit limitation.
- Preserves compatible explicit user settings after game updates. Find / refresh
  can safely rebase compatible intentions against fresh official definitions;
  removed, incompatible or uncertain settings remain available for manual review.
- Groups confirmed new editable settings separately. Uncatalogued/internal schema
  fields remain collapsed read-only diagnostics rather than guessed editable values.
- Reviews regeneration of existing app-owned settings mods using current official
  structure. Refreshing editor metadata does not install a package or change a profile.
- Displays the initial instruction once, shows the actual game/profile context
  during discovery, and retains normal loading, summary and refresh messages.

All v1.0.5 features, 16 languages, portable packaging and the official stable
updater are retained. The publisher reports that the exercised settings workflow,
package generation/installation and automatic refresh appear correct; earlier
ETS2 activation/gameplay checks apply only to their tested scenarios.

## Compatibility and migration limits

Generated mods still need review after game or source changes. Missing historical
official evidence cannot prove when a field was introduced. Renamed/removed fields,
changed types or structures and invalid input are not silently migrated. Unreadable
mods limit observed effective values. No universal future-version, map collection,
ATS gameplay or third-party compatibility is guaranteed.

Close the corresponding game before profile activation or replacing a potentially
loaded package. Existing source freshness, ownership, backup and recovery safeguards
remain in force. Original game/mod files are not edited.

## Installation and updates

Extract the complete official Windows x64 portable ZIP and run SCSModManager.exe.
.NET 10/WPF are bundled; keep THIRD_PARTY_NOTICES.txt and licenses/ beside the EXE.
Existing supported stable builds can update directly to the latest stable version;
there is no need to install intermediate releases. Updates require your action.

[Support](https://github.com/Abysimo/SCSModManager-Releases/discussions) ·
[Bug reports](https://github.com/Abysimo/SCSModManager-Releases/issues).
SCS Mod Manager is unofficial and is not affiliated with, endorsed or sponsored
by SCS Software.

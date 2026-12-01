# CLDR 49 snapshot

This directory contains a selected snapshot of Greek-related CLDR 49 source
files and the official CLDR keyboard-data archive. The snapshot was taken from
the release published on 2026-10-22.

- CLDR source repository: <https://github.com/unicode-org/cldr>
- Pinned source commit: `96e54b273d2da4ec6fbad350ba19ff23fa24a588`
- Release downloads and notes: <https://unicode.org/Public/cldr/49/>
- Keyboard archive: <https://unicode.org/Public/cldr/49/cldr-keyboards-49.zip>
- Keyboard archive SHA-512:
  `654748a7f8d69ef64ad976627328b3a5ce7d5c401261d86566f6e5f195f9353a0562ce6c3b713dfcf1360d5e999c00d77a1f9760707b04e839619a49fa91df85`

The release keyboard archive was inspected for this snapshot; it contains no
Greek-specific keyboard layout. The shared `keyboards/transform_keyboard.xml`
file records identifiers for Greek 220- and 319-type keyboards, but does not
define their key mappings.

Files copied from CLDR retain their original notices. CLDR data is subject to
the [Unicode terms of use](https://www.unicode.org/copyright.html).

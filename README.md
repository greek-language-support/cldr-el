# CLDR data for Greek

## Greek language and Unicode

This repository collects published information about how Greek is represented
and handled in Unicode-related standards and software data.
The initial focus is CLDR: first establish what is already published,
then document gaps and develop proposals for, e.g.,
additional Greek characters and more user-friendly keyboard input.

## Published baseline

The first snapshot is **Unicode CLDR 49**, released on 2026-10-22 and the
latest published release as of 2026-12-01. The copied XML files are from the
[`unicode-org/cldr` `release-49` source](https://github.com/unicode-org/cldr/tree/96e54b273d2da4ec6fbad350ba19ff23fa24a588).
The official [CLDR downloads page](https://cldr.unicode.org/index/downloads)
lists release dates and downloads.

| Local file | Upstream source | Contents |
| --- | --- | --- |
| [`data/cldr/49/main/el.xml`](data/cldr/49/main/el.xml) | [`common/main/el.xml`](https://github.com/unicode-org/cldr/blob/release-49/common/main/el.xml) | Greek locale data, including number and date formats, names, and exemplar characters. |
| [`data/cldr/49/annotations/el.xml`](data/cldr/49/annotations/el.xml) | [`common/annotations/el.xml`](https://github.com/unicode-org/cldr/blob/release-49/common/annotations/el.xml) | Greek-language annotations, including emoji names and keywords. |
| [`data/cldr/49/collation/el.xml`](data/cldr/49/collation/el.xml) | [`common/collation/el.xml`](https://github.com/unicode-org/cldr/blob/release-49/common/collation/el.xml) | Greek default collation settings: normalization and Greek-script reordering. |
| [`data/cldr/49/transforms/`](data/cldr/49/transforms) | [`common/transforms/`](https://github.com/unicode-org/cldr/tree/release-49/common/transforms) | CLDR Greek-to-Latin transliteration data, including BGN and UNGEGN variants. |
| [`data/cldr/49/keyboards/transform_keyboard.xml`](data/cldr/49/keyboards/transform_keyboard.xml) | [`common/bcp47/transform_keyboard.xml`](https://github.com/unicode-org/cldr/blob/release-49/common/bcp47/transform_keyboard.xml) | Shared BCP 47 keyboard-transform identifiers. It names historical Greek keyboard types `el220` and `el319`; it is not a keyboard layout. |
| [`data/cldr/49/keyboards/cldr-keyboards-49.zip`](data/cldr/49/keyboards/cldr-keyboards-49.zip) | [Official CLDR 49 keyboard archive](https://unicode.org/Public/cldr/49/cldr-keyboards-49.zip) | Published keyboard data package. It contains no Greek-specific layout in this release. |

The archive's SHA-512 is
`654748a7f8d69ef64ad976627328b3a5ce7d5c401261d86566f6e5f195f9353a0562ce6c3b713dfcf1360d5e999c00d77a1f9760707b04e839619a49fa91df85`.

These are source snapshots, not proposed edits. Keep later analysis and
proposals separate from the archived upstream files so that changes can be
compared against a stable baseline. CLDR files retain their upstream copyright
and licensing notices; see the [Unicode terms of use](https://www.unicode.org/copyright.html).

## Next steps

- Review the CLDR baseline and identify concrete gaps affecting Greek text or
  input.
- Collect additional Unicode and keyboard-standard sources, recording their
  versions, provenance, and licensing.
- Keep each proposed change traceable to evidence and suitable for discussion
  with the relevant Unicode and CLDR working groups.


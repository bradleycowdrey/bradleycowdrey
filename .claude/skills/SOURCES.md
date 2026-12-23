# Third-party skills

Copied unmodified from upstream (MIT, see each folder's LICENSE).

| Skill | Upstream | Commit |
|---|---|---|
| `/last30days` (v5.1.2) | [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill) `skills/last30days` | `d95277f2d684b4004383158cd71772e82dfd5cdb` |
| `/grill-me` | [mattpocock/skills](https://github.com/mattpocock/skills) `skills/productivity/grill-me` | `6634aff3416b6cd9cc6ac825ab68349096ff35eb` |
| `grilling` (required by `/grill-me`) | same, `skills/productivity/grilling` | same |

`last30days` omits upstream's demo assets, dev/eval scripts, and the plugin's Stop hook.
To update, re-copy from upstream and change the commit here.

On its first real run, `last30days` downloads a checksum-verified native helper from its own GitHub releases into `~/.local/share/last30days/bin`. Set `LAST30DAYS_ENGINE=python` to stay on the Python code in this repo.

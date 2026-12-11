# Scoop bucket: Smart Software Tools

[Scoop](https://scoop.sh) manifests for the Windows tools by Martin Niedergesäß – see [smart-software-tools.com](https://smart-software-tools.com/).

```powershell
scoop bucket add m3repo https://github.com/m3repo/scoop-bucket
scoop install m3repo/mdvu
```

| App | Description |
|-----|-------------|
| [mdvu](bucket/mdvu.json) | mdVü – fast native Markdown reader: Obsidian vaults and Git repos as a tree, full-text search, print and vector PDF export. Offline, no telemetry. [Project page](https://github.com/m3repo/mdvu) |

All apps install as portable versions; settings are kept in Scoop's `persist` folder and survive updates. `scoop uninstall <app> -p` removes them as well.

The apps themselves are free but proprietary – see the licence of each project. The manifests in this repository may be used freely.

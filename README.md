# SkyblockOverhaul Maven

Static Maven repository for SkyblockOverhaul libraries, served by GitHub Pages:

```kotlin
repositories {
    exclusiveContent {
        forRepository { maven("https://skyblockoverhaul.github.io/maven") }
        filter { includeGroup("net.sbo") }
    }
}
```

| Artifact | Description |
|---|---|
| `net.sbo:weaveui-26.1.2-fabric`, `net.sbo:weaveui-26.2-fabric`, `net.sbo:weaveui-26.3-fabric`, `net.sbo:weaveui-26.4-fabric` | [WeaveUI](https://github.com/SkyblockOverhaul/SBO-WeaveUI) – web-style UI library (WeaveUI License), from 0.13.0 |
| `net.sbo:guilib-<mc>-fabric` | GuiLib, the former name of WeaveUI (LGPL-3.0). Releases up to 0.12.20, no more updates |

Artifacts are published automatically by the release workflows of the respective projects. Do not edit by hand.

## WeaveUI documentation

https://skyblockoverhaul.github.io/maven/weaveui/ – generated static site in `weaveui/` (HTML, assets, in-game
screenshots in `weaveui/img/`). The pages in `guilib/` only redirect there, for old links. Edit the sources in `docs-src/` (`pages.py` = content, `build.py` = template,
`assets/` = CSS/JS) and rebuild:

```bash
python docs-src/build.py
```

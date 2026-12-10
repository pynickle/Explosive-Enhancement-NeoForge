# Explosive Enhancement (NeoForge)

[![Modrinth](https://img.shields.io/badge/Modrinth-1bd96a?style=for-the-badge&logo=modrinth&logoColor=white)](https://modrinth.com/mod/explosive-enhancement-neoforge)

**Explosive Enhancement** is a **_client-side_** visual Minecraft mod for **NeoForge** that makes explosions look cooler with custom particle effects and extensively customizable options. This is an unofficial NeoForge port of the original [Explosive Enhancement](https://modrinth.com/mod/explosive-enhancement) by Superkat32; no server-side installation is required.

## Features

Explosive Enhancement is a simple mod that makes explosions look better. It adds many new particles, any of which you can enable/disable at will. You can also completely enable/disable the mod via the config too!

- **Explosion particles**: blast wave, fireball, sparks (with configurable size and opacity), and a mushroom-cloud smoke effect.
- **Underwater explosions**: a dedicated underwater effect set (underwater blast wave, shockwave, sparks) plus a configurable number of bubbles for a very satisfying pop.
- **Dynamic sizing**: explosion effects scale with explosion power, separately tunable for normal and underwater explosions, with extra-power overrides for big and small explosions.
- **Extras**: emissive explosion rendering, always-show particles at distance and on lower particle settings, strict particle detection, and optional debug logs.
- The vanilla explosion and smoke particles can optionally be kept alongside, or instead of, the enhanced effects.

> Note: Explosive Enhancement is particle-based. Lowering Minecraft's particle visibility setting (Video Settings) may hide some or all of the enhanced effects — set it to `All` for the full experience.

## Supported Versions & Branches

| Minecraft Version | Branch | Java | Loader | Status |
| --- | --- | --- | --- | --- |
| `26.3` | `master` | Java 25 | NeoForge | Active (Primary) |

> Only Minecraft `26.3` is declared as supported by this branch.

## Configuration & Dependencies

- Almost every effect can be toggled and customized individually.
- Install **[YetAnotherConfigLib (YACL)](https://modrinth.com/mod/yacl)** to configure all options visually in-game (optional, strongly recommended). Without it, there is no in-game config screen — edit the config file directly instead.
- Configuration is stored in `config/explosiveenhancement.json` for direct editing.
- **NeoForge** for Minecraft 26.3 is required (client-side only; servers do not need this mod installed).

## Development & Building

- This branch (`master`) targets **Minecraft 26.3** on **Java 25** (single-module NeoForge layout via ModDevGradle).
- Compile and build the mod jar:

```bash
./gradlew compileJava
./gradlew build
```

- Launch a development client to test in-game:

```bash
./gradlew runClient
```

Found a bug or have a suggestion? Please open an issue on [GitHub](https://github.com/pynickle/Explosive-Enhancement-NeoForge).

## Acknowledgements

- Original mod by Superkat32. This project is an unofficial NeoForge port by ENC_Euphony, released under the MIT License (see [LICENSE](LICENSE)).

This page is for people who build MineQTT from source or work on its code. The source is in the [Mineqtt repository](https://github.com/OddHero/Mineqtt).

## Project layout

The build is a [Stonecutter](https://stonecutter.kikugie.dev/) multi-version project, set up like [minecraft-mod-template](https://github.com/OddHero/minecraft-mod-template).

- `common`, `fabric` and `neoforge` each have one Gradle project per Minecraft version, such as `:fabric:1.21.4`.
- The versions are listed in [`settings.gradle`](https://github.com/OddHero/Mineqtt/blob/main/settings.gradle).
- Each version's dependency versions are in [`versions/<minecraft>/gradle.properties`](https://github.com/OddHero/Mineqtt/tree/main/versions).
- The sources in `src/` are written for the active version: 26.2, set in [`stonecutter.gradle`](https://github.com/OddHero/Mineqtt/blob/main/stonecutter.gradle).
- The other versions compile a copy that Stonecutter rewrites.

How the copies are rewritten:

- `//? if >=1.21.5 {` … `//?} else {` … `//?}` comments choose code per version. The branch for the other versions stays commented out.
- `stonecutter.gradle` renames classes and methods that only changed their name (`Identifier`, `GuiGraphicsExtractor`, …).
- It also swaps imports for the stand-ins in `art.rehra.mineqtt.compat`. That package also holds the helpers that hide API changes behind one call.
- [`common/build.gradle`](https://github.com/OddHero/Mineqtt/blob/main/common/build.gradle) rewrites the data files a version reads differently: recipes before 1.21.2, the concrete tag before 26.2, and advancements on 26.3.

## Working on another version

1. In the IDE, run the Gradle task *Set active project to 1.21.4* (group `stonecutter`), or the one for the version you want.
2. Work on that version.
3. Run *Reset active project* before you commit. The active version's spelling is what the repository holds.

Java versions:

- Minecraft up to 1.21.11 needs Java 21.
- Minecraft 26.x needs Java 25.
- Gradle looks for both in the usual places.

## Building

| Command | What it does |
|---|---|
| `./gradlew build` | Builds and checks every version |
| `./gradlew :fabric:1.21.4:build` | Builds one version and loader |
| `./gradlew collectJars` | Copies all release jars to `build/libs` |

The client game tests run from 1.21.4 on.

## Development launches

Gradle generates IntelliJ run configurations, grouped under **Fabric** and **NeoForge**. Each loader has four:

| Configuration | What it starts |
|---|---|
| `Server:<loader>` | A dedicated server without a GUI |
| `Client:<loader>` | A client with DevAuth explicitly disabled |
| `Client:<loader>:Main` | A client with DevAuth, using the `main` account |
| `Client:<loader>:Alt` | A client with DevAuth, using the `alt` account |

- The login variants use the accounts in your existing DevAuth configuration. Account setup and tokens stay local; see the [DevAuth documentation](https://github.com/DJtheRedstoner/DevAuth#configuration-file).
- All four configurations for a loader share that loader's existing run directory.
- To regenerate the configurations, run `./gradlew :fabric:26.2:ideaSyncTask :neoforge:26.2:ideaSyncTask` (or the version you work on).
- The matching Gradle launch tasks are `runServer`, `runClient`, `runClientDevMain` and `runClientDevAlt` in each version's loader project, such as `:fabric:26.2:runClient`.

> **Note:** If an existing IntelliJ configuration keeps old JVM arguments after a dependency upgrade, remove that configuration and regenerate it. Loom preserves JVM arguments in existing application configurations.

## Checks and end-to-end tests

- `./gradlew check` runs the regression checks of every version.
- [`e2e/`](https://github.com/OddHero/Mineqtt/blob/main/e2e/README.md) holds the Docker environment (Mosquitto 2 and 1.5, Home Assistant) and the manual end-to-end checklist.
- The architecture is described in [`.github/mineqtt-architecture.md`](https://github.com/OddHero/Mineqtt/blob/main/.github/mineqtt-architecture.md).

## Releases

GitHub Actions builds both loaders for every Minecraft version and runs `./gradlew build` (all checks) on every push to `main` and on pull requests. The jars are attached to the run for two weeks.

A release publishes the version in [`gradle.properties`](https://github.com/OddHero/Mineqtt/blob/main/gradle.properties) (`mod_version`) for Fabric and NeoForge on every Minecraft version:

- a GitHub release with all jars;
- one Modrinth version per loader and Minecraft version, numbered `<mod_version>+<minecraft>`;
- each with that version's section of [`CHANGELOG.md`](https://github.com/OddHero/Mineqtt/blob/main/CHANGELOG.md).

To release:

1. Set `mod_version`, add its `## <version>` section to `CHANGELOG.md` and merge to `main`.
2. Push a tag that equals the version: `git tag 0.8.0 && git push origin 0.8.0` (`v0.8.0` works as well). Or start the *Release* workflow by hand on the Actions tab.

A version with `-alpha`, `-beta` or `-rc` is published as a pre-release on GitHub and as an alpha or beta on Modrinth.

The workflow needs the repository secret `MODRINTH_TOKEN`: a Modrinth personal access token with the *Create versions* scope.

- Re-running a failed release is safe. The GitHub release gets its files replaced, and a jar that Modrinth already lists is skipped.
- To see what would be uploaded without sending anything, run `MODRINTH_DEBUG=true MODRINTH_TOKEN=x ./gradlew :fabric:26.2:modrinth :neoforge:26.2:modrinth`.

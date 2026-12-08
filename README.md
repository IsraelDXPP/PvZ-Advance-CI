# PvZ-Advance-CI

Build and release workflows for the PvZ-AdvanceTX decompilation
(`https://github.com/IsraelDXPP/PvZ-AdvanceTX`). The workflows check the
source repository out (`SOURCE_REPO`) and build it.

| Workflow | Builds |
| --- | --- |
| `.github/workflows/build-androidtv.yml` | Windows, macOS, Linux, Android, iOS (unsigned IPA) and the release |
| `.github/workflows/build-advancetx-uwp.yml` | UWP |

## Game assets in every build

`build.yml` downloads the game assets from the private
`IsraelDXPP/PvZ-Advance-GameAssets` repository (job `game-assets`) and every
build ships with them: desktop builds carry them next to the executable, and
the Android, iOS, UWP, Switch and PS4 packages carry the folder each platform
reads. `wide/` is used for the widescreen source refs and `standard/` for
`main`.

That repository grants this one a read-only deploy key, stored here as the
`GAMEASSETS_DEPLOY_KEY` secret: no account token is kept in this public
repository, and the key cannot push.

## Keep it in sync with the source repository

The source repository carries its own copy of the pipeline in
`.github/workflows/build.yml`. **The two are one pipeline kept in two places:**

- A change to a workflow, or to something a job packs (`ios/`, `android/`,
  `Shaders/*.scbp`, `ios/setup.ios.env`, preset names, the `vcpkg.json`
  baseline, asset copy steps), is made in **both** repositories in the same
  round of work.
- The files are not byte-identical (this repository uses a token to check the
  source out and has the release and UWP jobs): port the change, not the file.
- Validate the YAML in both before pushing.

The rule is written down in the source repository's `CLAUDE.md`,
`AGENTS.md` (rule 14) and `docs/upstream.md`.

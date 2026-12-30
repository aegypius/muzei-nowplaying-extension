# Changelog
All notable changes to this project will be documented in this file. See [conventional commits](https://www.conventionalcommits.org/) for commit guidelines.

- - -
## v0.1.2 - 2026-12-30
#### Documentation
- write down the release procedure (#6) - (fb23df9) - Nicolas LAURENT
#### Build system
- upgrade Gradle, AGP, Kotlin and the pinned images (#5) - (86233b7) - Nicolas LAURENT
#### Miscellaneous Chores
- pin the toolchain image to a new digest - (e86473b) - github-actions[bot]

- - -

## v0.1.1 - 2026-08-16
#### Bug Fixes
- harden the supply chain and cap the artwork buffer (#3) - (73b6867) - Nicolas LAURENT
- add the missing final newline to the changelog - (63acfc0) - aegypius
#### Continuous Integration
- stop treating the key alias as a secret - (f536480) - aegypius
#### Miscellaneous Chores
- pin the toolchain image to a new digest - (06b10ee) - github-actions[bot]

- - -

## v0.1.0 - 2026-08-16
#### Features
- let players be blocked, so a video cannot claim the wallpaper - (5659b45) - aegypius
- give the app an icon instead of the stock Android one - (f2eadab) - aegypius
- add a settings screen with an unmetered-only gate - (882a109) - aegypius
- reject artwork too small to be a wallpaper - (79a130f) - aegypius
- choose the sample albums by taste rather than by mine - (61dd984) - aegypius
- restore the last album, and show a sample before anything plays - (94f0405) - aegypius
- decline every notification type the listener could receive - (8d7d0df) - aegypius
- ask for notification access from a setup screen Muzei launches - (4987cd2) - aegypius
- publish the album from the media session that is actually playing - (9bfd858) - aegypius
- derive album key, artwork URL and artist fallback in :domain - (c2f7094) - aegypius
- derive versionCode and versionName from version.properties - (ac403a4) - aegypius
- publish artwork to Muzei from a registered art provider - (5f426a3) - aegypius
#### Bug Fixes
- keep a blocked app's name and icon when the list is cleared - (5a42e23) - aegypius
- make pre-commit jobs survive an empty file list - (eac6bf1) - aegypius
#### Documentation
- record signing releases on tags, and amend ADR-0004 - (3c277af) - aegypius
- record that CI refuses a raised codeEpoch - (21efdab) - aegypius
- name the player, the blocked player and the displaced album - (dc59d90) - aegypius
- confirm the toolchain works under docker as well as podman - (f907748) - aegypius
- confirm the settings screen on the device - (b1385aa) - aegypius
- the README said this was not implemented, which is no longer true - (5f6c535) - aegypius
- confirm the first-run path on a clean install - (b70103f) - aegypius
- confirm Obtainium install and in-place update work on hardware - (3d1c179) - aegypius
- confirm media sessions work with all notification types declined - (294acca) - aegypius
- record the Obtainium constraints found by reading its source - (699596c) - aegypius
- correct PRIVACY.md on which app makes the network request - (0948f78) - aegypius
- correct ADR-0004 on debug builds, and re-sequence for phone feedback - (7406728) - aegypius
- record that Obtainium's link re-sorting is load-bearing - (3e7b8ae) - aegypius
#### Build system
- accept the signing password from the environment - (c060408) - aegypius
- name and prune dist/ output - (dfef3e6) - aegypius
- sign release builds with a keystore kept outside the repository - (60e4ec0) - aegypius
- lint the Containerfile with hadolint on pre-commit - (a47de2c) - aegypius
- drop the Windows Gradle wrapper script - (2473687) - aegypius
- create the Gradle build with :app and :domain - (9a3c14a) - aegypius
- wire justfile recipes to the container targets - (b3c3656) - aegypius
- add multi-target Containerfile for toolchain and serve - (01af311) - aegypius
#### Continuous Integration
- pin the actions by commit SHA, and update them - (8cc6d29) - aegypius
- sign and publish a release APK on a tag - (508968b) - aegypius
- verify codeEpoch in CI, not only in the commit hook - (e17c424) - aegypius
- correct what the workflows and their docs claim - (9355d80) - aegypius
- run the tests and the existing checks on every push - (7e39ff8) - aegypius
- publish the build toolchain to the registry - (6fdde1f) - aegypius
#### Miscellaneous Chores
- pin the toolchain image to a new digest - (77908d5) - github-actions[bot]
- pin the toolchain image to a new digest - (121477e) - github-actions[bot]
- pin the toolchain image to a new digest - (276e966) - github-actions[bot]
- move the version substitution into a private just recipe - (bfa52a9) - aegypius
- fold test-only into an optional filter argument on test - (1fc8fcd) - aegypius
- rename the check recipe to test, and add a filtered variant - (144fc7a) - aegypius
- report only job outcomes from lefthook - (b96f7a8) - aegypius
- convert lefthook config from YAML to TOML - (0160979) - aegypius
- add lefthook for fast pre-commit quality gates - (2166235) - aegypius
- add justfile with check, build and release recipes - (0dd0aa2) - aegypius
- configure cocogitto for versioning and changelog - (ca511b6) - aegypius
- record codeEpoch from the first commit - (7ccefc7) - aegypius
- initialise repository with design records and boilerplate - (5d7530c) - aegypius

- - -

Changelog generated by [cocogitto](https://github.com/cocogitto/cocogitto).

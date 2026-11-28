# Quickstart

1. Use Java 26 and the repository Maven configuration.
2. Run the focused Entropic Scar service tests.
3. Run `mvn spotless:apply` and verify no unrelated formatting diff.
4. Run the relevant Maven test suite and compile/package gate.
5. Confirm `git diff upstream/master` contains only the intended Java source and
   test files before pushing the upstream PR branch.

Manual regression scenario: a Saar player with Carrier II, a cruiser in tile
114, one strategy token, and Floating Factory II unowned enters status scoring.
The bot must not record no public objective before the Scar prompt. After the
upgrade, Develop Weaponry remains scoreable through normal controls.

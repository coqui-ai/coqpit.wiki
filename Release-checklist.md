Creating and publishing a new release:

  - Bump the version in the [VERSION](https://github.com/coqui-ai/coqpit/blob/main/VERSION) file
  - Commit this change (preferably by its own in a separate commit). Eg: `git commit -m "Bump VERSION to 0.0.8"`
  - Push to main
  - Create and publish new release with the tag matching the version with a `v` before the SemVer version, eg: `v0.0.8`
  - Monitor the release workflow in [actions](https://github.com/coqui-ai/coqpit/actions)
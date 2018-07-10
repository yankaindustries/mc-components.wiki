### If you're a developer
  - Create a branch off `develop`
  - Create a PR with your changes
  - Get the PR approved, and it will be merged into develop to be release with the next version bump.

### If you're a release manager
When a new version is ready to be released, run `npm version` from the current `develop` branch (make sure to pull all changes!).  When run, `npm version` will:
- Run the test suite
- Build all necessary files for distribution
- Version the `package.json file`
- Push a release tag to the `develop` branch on github
- Publish this release to `npmjs.org`

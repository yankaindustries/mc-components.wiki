### If you're a developer
  - Create a branch off `develop`
  - Create a PR with your changes
  - Get the PR approved, and it will be merged into develop to be release with the next version bump.

### If you're a release manager
When a new version is ready to be released:
- Check out the current `develop` branch (make sure to pull all changes!)
- Run `npm version`, passing in `patch`, `minor`, or `major` like so:
```
npm version patch
```

Running `npm version` will:
- Run the test suite
- Build all necessary files for distribution
- Version the `package.json file`
- Tag this version on github
- Publish this release to `npmjs.org`

## Version criteria
You might be wondering how to determine what version your release warrants! We have the following guidelines:

### For patch
A patch should be used for bugfixes and hotfixes *that are backwards compatible*.  These should be able to be merged in without breaking any of mc-components dating back to the previous minor release.

### For minor
Your release has:
- Breaking bugfixes or hotfixes
- Added functionality (new component)

### For major
This is a big one.  Tons of new features, a rewrite, or a big architectural change that will require users to reimplement mc-components.  Odds are you'll never be versioning to major without the repo maintainers.

Now publish your changes with
```
npm publish
```
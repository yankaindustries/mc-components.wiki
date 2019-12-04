# Releasing mc-components
- [Prerequisites](#Prerequisites)
- [Versioning](#Versioning)
- [Drafting a release](#Drafting-a-release)
- [Update Storybook](#Update-Storybook)
- [Integrate](#Integrate)

## Prerequisites
Before being able to release, request permissions from an mc-components admin (@jstnjns or @stephenp).  You'll need to get access for:
- Publishing on npmjs.com
- Pushing directly to the `develop` branch
- Your terminal is logged in (`npm login`) and your npm account has 2FA

## Versioning
- Check out the current `develop` branch (make sure to pull all changes!)
- Run `npm version`, passing in [`patch`](#Patch), [`minor`](#minor), or [`major`](#major) like so:

```
npm version patch
```

Running `npm version` will:
- Run the test suite
- Build all necessary files for distribution
- Version the `package.json file`
- Tag this version in the repo

Now publish your release to [npmjs.com](https://www.npmjs.com/package/mc-components):
```
npm publish
```


You might be wondering how to determine what version your release warrants! We have the following guidelines:

#### Patch
A patch should be used for bugfixes and hotfixes *that are backwards compatible*.  These should be able to be merged in without breaking any of mc-components dating back to the previous minor release.

#### Minor
Your release has:
- Breaking bugfixes or hotfixes
- Added functionality (new component)

#### Major
This is a big one.  Tons of new features, a rewrite, or a big architectural change that will require users to reimplement mc-components.  Odds are you'll never be versioning to major without the repo maintainers.

## Drafting a release
Now that a new version of mc-components is on github and npm, you'll need to communicate what's been changed to the rest of the team.  

Compile a list of all commits in this release (you can look on the `develop` branch to see any new commits).

Now go to the [releases page](https://github.com/yankaindustries/mc-components/releases) and draft a new release!  Publishing your release should automatically push a message to Slack detailing the new version.  You can call attention to it with a `@here` to let the devs know a new version has been released.

Please reference [a previous release](https://github.com/yankaindustries/mc-components/releases/tag/v1.12.0) for an idea of what should be included.

### Update Storybook
`yarn deploy` - simple as pie

### Integrate
Now that mc-components has been versioned, you'll need to go to your main repo and update the package reference in the `package.json` file there, run `yarn install` and verify there are no breaking changes!

You can do some visual regression testing using the [browser automation suite](http://browser-automation-dev.s3-website-us-east-1.amazonaws.com/yankaindustries/masterclass/accomplice-staging-pr-11860/suites/35eebd90-a18d-11e9-890f-a5964d30593f) we've set up.
## Contributing Code
  - Create a branch off `develop`
  - Create a PR with your changes
  - Get the PR approved, and it will be merged into develop to be release with the next version bump.

## Releasing a new version of mc-components
Before being able to release, request permissions from an mc-components admin (@jstnjns or @stephenp).  You'll need to get access for:
- Publishing on npmjs.com
- Pushing directly to the `develop` branch

Once you have permission:
- Check out the current `develop` branch (make sure to pull all changes!)
- Run `npm version`, passing in `patch`, `minor`, or `major` like so:

```
npm version patch
```

Running `npm version` will:
- Run the test suite
- Build all necessary files for distribution
- Version the `package.json file`
- Tag this version on 

### Versioning criteria
You might be wondering how to determine what version your release warrants! We have the following guidelines:

#### Patch
A patch should be used for bugfixes and hotfixes *that are backwards compatible*.  These should be able to be merged in without breaking any of mc-components dating back to the previous minor release.

#### Minor
Your release has:
- Breaking bugfixes or hotfixes
- Added functionality (new component)

#### Major
This is a big one.  Tons of new features, a rewrite, or a big architectural change that will require users to reimplement mc-components.  Odds are you'll never be versioning to major without the repo maintainers.

### Final Step!
Publish your release to `npmjs.org:

```
npm publish
```

### After you've published
Now that a new version of mc-components is on github and npm, you'll need to communicate what's been changed to the rest of the team.  

#### Drafting a Slack release
Compile a list of all commits on the `develop` branch (https://github.com/yankaindustries/mc-components/commits/develop)by looking at new commits since the previous version.

Here's a sample of a typical release message for posting to the #mc-components-dev channel in Slack:

https://ourmasterclass.slack.com/archives/CGH3BN06M/p1572395956000400
```
mc-components has been versioned from `1.11.4` to `1.11.5`.

This is a `patch` release and is backwards compatible!

*Important Note for Devs!* - Moving forward we'd like to use the wrapping classes `.mc-theme-light` and `mc-theme-dark` instead of `mc-invert`.  You can read more on the storybook page at Utilities > Theme here: https://yankaindustries.github.io/mc-components/?path=/story/foundation-utilities--theme

# Changelog

*Fix hr text modifier color*
https://github.com/yankaindustries/mc-components/pull/603
Fixing hr text modifier inverted color according to Figma's design

*Updating documentation for themes*
https://github.com/yankaindustries/mc-components/pull/604
Add documentation for the change from `mc-invert` to `mc-theme-light` and `mc-theme-dark`

*Adding icon sizing documentation*
https://github.com/yankaindustries/mc-components/pull/605
Add better documentation for the icon sizing class helpers

*Updating all assets to be local to storybook*
https://github.com/yankaindustries/mc-components/pull/606
We had a few examples in storybook referencing assets on cloudfront, cloudinary, etc. This updates all assets to live in a folder called storybook-static which is compiled on yarn start as well as when assets are added. You can access any assets at `/path/to/file` and it should "just work"!
```

#### Drafting a github release
In addition to notifying mc-components devs about the changes in this release, you should also post the same message to github as a release:

https://github.com/yankaindustries/mc-components/releases

Typically this is only done for minor or major releases, but we should most likely do this for patches as well.

### Integrate mc-components in your project
Now that mc-components has been versioned, you'll need to go to your main repo and update the package reference in the `package.json` file there, run `yarn install` and verify there are no breaking changes!
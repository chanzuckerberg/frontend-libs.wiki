❗ Publishing can only be done by Chan Zuckerberg Initiative employees ❗

## Prerequisites

1. Make sure you're in the chanzuckerberg organization on npm
2. Turn on 2-factor authentication for npm

## Publish

1. Make sure everything is green on [CI](https://github.com/chanzuckerberg/frontend-libs/actions)
2. Run `yarn publish-packages`. This uses Lerna to detect which packages have changed, and will prompt you for new version numbers.
3. When choosing version numbers, use [Semantic Versioning](https://semver.org/).
4. The script will
   - Update package.json files with the new version numbers
   - Add the appropriate git tags
   - Push those git tags to GitHub
   - Publish the package to npm

## Update release notes

1. After publishing releases, go to the [releases page](https://github.com/chanzuckerberg/frontend-libs/releases)
2. Click the "edit" button for any new releases
3. Add release notes for each, with sections for each Breaking, Features, Bugfixes, and Maintenance. For example

   ```md
   ### Breaking
   - Breaking change 1
   - Breaking change 2

   ### Features
   - A new feature

   ### Bugfixes
   - Some bug fix

   ### Maintenance
   - Updated some dependencies
   - Updated some config
   ```
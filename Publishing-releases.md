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
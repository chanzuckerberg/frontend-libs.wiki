This project is a monorepo, which means it contains multiple separate projects. Getting started isn't any different than a normal repo, though.

## Setup

### Requirements

Ensure you have the following installed

- [Node](https://nodejs.org/en/)
- [Yarn](https://classic.yarnpkg.com/en/)

### Clone the project

Clone the repo by navigating to the location on your system where you want the project to live, and running

```sh
git clone git@github.com:chanzuckerberg/frontend-libs.git
```

When that's done, navigate to the project directory

```sh
cd frontend-libs
```

### Install dependencies

Install the dependencies for all projects with a single command

```sh
yarn install
```

## Working in the monorepo

### Packages

Each directory under the `packages/` directory is its own npm package, complete with their own package.json and README.md files.

These can have dependencies between each other, which is made possible by [yarn workspaces](https://classic.yarnpkg.com/en/docs/workspaces/).

To run a command for a package, there are two options:

1. `cd` into the package directory, and directly run a command

   ```sh
   cd packages/eslint-plugin-stories
   yarn add --dev @types/eslint
   ```
2. Run `yarn workspace <package-name> <command>` from the root of the monorepo

   ```sh
   yarn workspace eslint-plugin-stories add --dev @types/eslint
   ```

When adding a dependency between packages in the monorepo, you'll need to specify a version. Otherwise, yarn will try to fetch the package from the registry, instead of locally (see https://github.com/yarnpkg/yarn/issues/4878).

```sh
yarn workspace my-awesome-package add @chanzuckerberg/eslint-plugin-stories@1.0.1
```

### Naming

The name of each package (specified in the package.json's `name` field) is the package's directory name prefixed by `@chanzuckerberg/`. For example, the name of the package under `packages/eslint-plugin-stories` is `@chanzuckerberg/eslint-plugin-stories`.

### Tests and linting

Run the tests for all packages at once by running `yarn test` at the root of the monorepo.

Likewise, run eslint for all packages with `yarn lint`.

### TypeScript

We use [TypeScript project references](https://www.typescriptlang.org/docs/handbook/project-references.html) to specify the relationships between projects for the TypeScript compiler. This makes compilation (the `yarn build` script) very fast. But it means we have to keep the references between projects up to date in their tsconfig.json files.

Luckily, we have a utility to do that for us.

`yarn check-ts-references` will see if any project references are out of date, and runs on CI.

`yarn update-ts-references` will automatically detect the relationships between projects, and update the tsconfig.json files as necessary. Note that you may have to run `yarn lint:fix` after updating project references, to make sure everything is formatted properly.

### Publishing

We use [Lerna](https://github.com/lerna/lerna) to publish the packages. When you're ready to publish, simply run the `yarn publish-packages` script.

It will detect which packages have changed, and prompt you for the new version numbers for them. Once you've made those selections, it will update the version numbers in the affected package.json files, add git tags, and publish the packages to npm. So be sure everything is green first!
This project is a monorepo, which means it contains multiple separate projects. Getting started isn't any different than a normal repo, though.

- [Setup](#setup)
  - [Requirements](#requirements)
  - [Clone the project](#clone-the-project)
  - [Install dependencies](#install-dependencies)
- [Working in the monorepo](#working-in-the-monorepo)
  - [Packages](#packages)
  - [Naming](#naming)
  - [Tests and linting](#testing-and-linting)
  - [TypeScript](#typescript)
  - [Dependencies](#dependencies)
    - [package-lock.json files](#package-lockjson-files)
    - [dev dependencies](#dev-dependencies)

## Setup

### Requirements

Ensure you have the following installed

- [Node](https://nodejs.org/en/)
- (Optional) You can install the right version of Node and npm via [nodenv](https://github.com/nodenv/nodenv) by running `nodenv install`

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
npm install
```

## Working in the monorepo

### Packages

Each directory under the `packages/` directory is its own npm package, complete with their own package.json and README.md files.

These can have dependencies between each other, which is made possible by [npm workspaces](https://docs.npmjs.com/cli/v9/using-npm/workspaces?v=true).

To run a command for a package, there are two options:

1. `cd` into the package directory, and directly run a command

   ```sh
   cd packages/eslint-plugin-stories
   npm intall --save-dev @types/eslint
   ```
2. Run `npm --workspace <package-name> <command>` from the root of the monorepo

   ```sh
   npm --workspace eslint-plugin-stories install --save-dev @types/eslint
   ```

When adding a dependency **_between packages in the monorepo_**, you should specify `workspace:*` as the version.

### Naming

The name of each package (specified in the package.json's `name` field) is the package's directory name prefixed by `@chanzuckerberg/`. For example, the name of the package under `packages/eslint-plugin-stories` is `@chanzuckerberg/eslint-plugin-stories`.

### Tests and linting

Run the tests for all packages at once by running `npm run test` at the root of the monorepo.

Likewise, run eslint for all packages with `npm run lint`.

### TypeScript

We use [TypeScript project references](https://www.typescriptlang.org/docs/handbook/project-references.html) to specify the relationships between projects for the TypeScript compiler. This makes compilation (the `npm run build` script) very fast. But it means we have to keep the references between projects up to date in their tsconfig.json files.

Luckily, we have a utility to do that for us.

`npm run check-ts-references` will see if any project references are out of date, and runs on CI.

`npm run update-ts-references` will automatically detect the relationships between projects, and update the tsconfig.json files as necessary. Note that you may have to run `npm run lint -- --fix` after updating project references, to make sure everything is formatted properly.

### Dependencies

#### package-lock.json files

There should be only a single package-lock.json file, at the top level of the repo. Individual packages should not have there own lockfile.

NPM knows how to operate in the monorepo, and will handle this automatically.

#### dev dependencies

All dev dependencies should be added at the top-level. So individual packages should not specify their own dev dependencies. Likewise, individual packages generally shouldn't implement their own test/lint/dev commands. `npm run test` or `npm run lint` at the top level will test and lint all packages.

This ensures that all packages use the same versions of dev dependencies, such as Jest, TypeScript, and eslint.
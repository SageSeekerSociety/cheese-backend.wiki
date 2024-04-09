# Contributing to cheese-backend

## Prerequisites

After cloning this repository, you need to install the necessary tools and dependencies. We recommend using the development container, while you can also install the tools and dependencies manually.

### Development Container

You can avoid local dependency installation as this repository includes a [development container](../.devcontainer) that contains all the necessary tools and dependencies.

With [Remote Development extension pack](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.vscode-remote-extensionpack) for [Visual Studio Code](https://code.visualstudio.com/), when you open the project directory, you will see a notification to open the repository in the development container. Click the notification to open the repository in the development container. Brew a cup of coffee, wait 2-5 minutes for the container to build, and all your development needs are at your fingertips. Ready to go? Happy coding!

### Manual Installation

If you prefer to install the tools and dependencies manually, you need to install the following tools:

- [Git](https://git-scm.com/downloads)
- [Node.js](https://nodejs.org/en/download/), **x64**, version `>=18.15.x`
- [pnpm](https://pnpm.io/installation), follow the [installation guide](https://pnpm.io/installation#using-corepack)
- [FFmpeg](https://ffmpeg.org/download.html), via `winget install --id FFmpeg.FFmpeg` on Windows, or `apt install ffmpeg` on Linux
- [PostgreSQL](https://www.postgresql.org/download/), version `>=13.x`, make sure your profile path [only contains](https://www.enterprisedb.com/docs/supported-open-source/postgresql/troubleshooting/#multi-byte-characters-in-user-name) ASCII letters
- [Elasticsearch](https://www.elastic.co/downloads/elasticsearch)

## Build and Run

### Configeration

The configuration of the application is managed by the `.env` file. You can copy the `sample.env` file to `.env` and modify the values as needed.

```bash
cp sample.env .env
```

### Building

Nest.js is a framework that can be run directly without building, but you can still build the app with the following command:

```bash
pnpm build
```

If you add to or modify .prisma files, you need to recompile the Prisma client with the following command:

```bash
pnpm build-prisma
```

### Running

For development, you can run the app with the following command:

```bash
pnpm run start
```

With watch mode, the app will be recompiled automatically when you modify the source code.

```bash
pnpm run start:dev
```

### Testing

Our primary testing approach involves e2e tests, as the app focuses extensively on CRUD operations, and the e2e tests can test the app more comprehensively.

```bash
# run all tests
pnpm run test

# run all tests with coverage report
pnpm run test:cov
```

With the commands above, all tests, including e2e tests and unit tests, will be run.

### Debugging

## Work Branches

The development workflow is based on the [Gitflow Workflow](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow). The repository has two main branches: `main` and `dev`. The `main` branch is the production branch, and the `dev` branch is the development branch. All feature branches should be created from the `dev` branch and merged back into the `dev` branch.

There are several tools to ensure the quality of the codebase, such as linters, formatters, git hooks, and CI/CD pipelines. However, it is more important to truly get into the habit of these kinds of workflows and practices, as they are essential for a smooth development process:

1. **Create a issue**: Before starting any work, create an issue in the repository. This issue should describe the feature or bug you are working on and should be assigned to you.

2. **Create a branch**: Checkout a new branch from the `dev` branch with a descriptive name. For example, if you are working on a feature to add user authentication, you can name the branch `feat/user-auth`.

3. **Write code**: Write the code for the feature or bug fix. Follow the best practices and conventions of the language and framework you are using.

4. **Commit changes**: Commit your changes frequently with descriptive commit messages. Use the imperative mood under [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/) format, and keep the message short and concise.

5. **Write tests**: Write tests for the code you have written. Make sure to cover all edge cases and scenarios. Make sure test coverage is high and all tests pass. You could also follow the TDD approach and write tests before writing the code.

6. **Create a pull request**: Once you have completed the work, create a pull request from your branch to the `dev` branch. The pull request should reference the issue you are working on and should include a detailed description of the changes.

7. **Review code**: Ask a colleague to review your code. Make sure the code follows the best practices and conventions of the language and framework you are using. Make sure the code is clean, readable, and maintainable.

8. **Merge `dev` into your branch**: After the review, merge the `dev` branch into your branch to resolve any conflicts. Be very careful, and make sure the code still works as expected.

## VSCode Environment

We recommend you to use VSCode to develop this app. We strongly recommend you to install the following extensions as a basic development environment:

[Prisma Import](https://marketplace.visualstudio.com/items?itemName=ajmnz.prisma-import) to help you view and edit the Prisma schema file. Do not use the official Prisma extension, because it does not support the prisma-import syntax, which is used in our project.

In addition, you can install the following extensions for better development experience. However, they are not necessary, and you can choose alternatives if you like.

[Git Extension Pack](https://marketplace.visualstudio.com/items?itemName=donjayamanne.git-extension-pack) to help you manage the git repository.

[JavaScript and TypeScript Nightly](https://marketplace.visualstudio.com/items?itemName=ms-vscode.vscode-typescript-next&ssr=false#qna) for better TypeScript language support.

[vscode-openapi-viewer](https://marketplace.visualstudio.com/items?itemName=AndrewButson.vscode-openapi-viewer) to help you view the OpenAPI document.

Xterm.js is maintained by several core team members, but we would love to receive contributions from everyone!

To contribute either code, documentation or issues to xterm.js please read the [Contributing document](https://github.com/xtermjs/xterm.js/blob/master/CONTRIBUTING.md) beforehand. All you need to contribute is an editor that supports JavaScript/TypeScript, a browser. You will need Node.js installed locally to get all the features working in the demo.

## Running the Demo

The xterm.js repo contains a barebones demo implementation, designed for the development and evaluation of the library only. Note that exposing the demo to the public as is would introduce security risks for the host.

Below you can find instructions on how to run the demo on different platforms. We recommend using [Yarn](https://yarnpkg.com/lang/en/) to make sure the dependencies are installed correctly but npm should work most of the time. You will also need variable dependencies for the [node-pty](https://github.com/Microsoft/node-pty) dependency like python and make, see [detailed instructions here](https://github.com/Microsoft/node-pty#dependencies).

### Linux or macOS

First, be sure that a C++ compiler such as GCC-C++ or Clang is installed, then run the following commands in your terminal:

```bash
yarn
yarn start      # Run this in its own terminal
yarn run watch  # Run this in its own terminal
```

Then open http://127.0.0.1:3000 in a web browser to access the demo.

### Windows

First, ensure [node-gyp](https://github.com/nodejs/node-gyp) is installed and configured correctly, then run the following commands in your terminal:

```bash
yarn
yarn start      # Run this in its own terminal
yarn run watch  # Run this in its own terminal
```

Then open http://127.0.0.1:3000 in a web browser to access the demo.

*Note: Do not use ConEmu, as it seems to break the demo for some reason.*

### Development Container

If you have Docker and VS Code installed you can open an xterm.js development container without needing to install node and the other build dependencies, just install the [Remote Containers extension](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-containers), open the folder and then reopen the folder via the notification. Once the window is initialized run the following in the integrated terminal:

```bash
yarn
yarn watch  # Run this in its own terminal
yarn start  # Run this in its own terminal
```

### SourceLair

SourceLair will run the demo and builder in parallel automatically. Just make sure to choose the "Node.js" project type, when cloning the xterm.js repo (or just use this shortcut; https://lair.io/xtermjs/xtermjs).

Then open your project's [Public URL](https://help.sourcelair.com/projects/the-public-url/) to access the demo.

### Foreman (or other Procfile runner)

First, be sure that a C++ compiler such as GCC-C++ or Clang is installed, then run the following commands in your terminal:

```bash
yarn
foreman start  # Replace foreman with "honcho", "forego" etc. depending on your runner
```

Then open http://0.0.0.0:3000 in a web browser to access the demo.

## Testing

Tests are run using the following npm scripts:

- `yarn test [pattern1 [pattern2...]]`: This runs both unit tests and the linter. Pass in specific patterns to run only a subset of tests.
- `yarn test-api [--headless]`: This runs the API integration test, you must have the server server (`yarn start`) running to run these. Add `--headless` to run in headless mode.

## Architecture

### Layering

The project is in the process of moving to a new layered architecture (https://github.com/xtermjs/xterm.js/issues/1507) where the project is split into 3 modules:

- `common` - This is the lowest level module, it can run in either a browser or a node.js environment and does not depend on anything.
- `browser` - This can run only in a browser environment and depends on `common`
- `public` - This can run only in a browser environment and depends on `common` and `browser`. The purpose of this module is to provide the *public* API defined in [xterm.d.ts](https://github.com/xtermjs/xterm.js/blob/master/typings/xterm.d.ts).

These 3 modules will have TypeScript's strict mode turned on when the transition is complete, reducing the chance we'll hit bugs related to non-strict TS. Any code outside of `common` and `browser` has yet to be moved to the new architecture.

### Addons

Addons built by the xterm.js team are located in this repository under the `addons/` folder. They are in their own separate folders and are treated as individual npm modules, but during development they leverage the dependencies in the [root-level package.json](https://github.com/xtermjs/xterm.js/blob/master/package.json) file.

## Enabling debug mode

Xterm.js has a debug mode that allows you to view what's being evaluated by the terminal. To enable this mode, run the demo and execute the following in the console:

```js
term.setOption('logLevel', 'debug');
```

Any data sent to the terminal should be output in the console.

## Third party dependencies

We prefer to not include any non-dev third party dependencies in order to keep our code minimal, performant and secure. If you plan on adding a dependency on a third party library it's a good idea to discuss the need in an issue with the maintainers first.
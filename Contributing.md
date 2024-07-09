Xterm.js is maintained by several core team members, but we would love to receive contributions from everyone!

To contribute either code, documentation or issues to xterm.js please read the [Contributing document](https://github.com/xtermjs/xterm.js/blob/master/CONTRIBUTING.md) beforehand. All you need to contribute is an editor that supports JavaScript/TypeScript, a browser. You will need Node.js installed locally to get all the features working in the demo.

## Running the Demo

The xterm.js repo contains a barebones demo implementation, designed for the development and evaluation of the library only. Note that exposing the demo to the public as is would introduce security risks for the host.

Below you can find instructions on how to run the demo on different platforms. We recommend using [Yarn](https://yarnpkg.com/lang/en/) to make sure the dependencies are installed correctly but npm should work most of the time. You will also need variable dependencies for the [node-pty](https://github.com/Microsoft/node-pty) dependency like python and make, see [detailed instructions here](https://github.com/Microsoft/node-pty#dependencies).

### Linux or macOS

First, be sure that a C++ compiler such as GCC-C++ or Clang is installed, then run the following commands in your terminal:

```bash
yarn
yarn setup
yarn start      # Run this in its own terminal
yarn run watch  # Run this in its own terminal
```

Then open http://127.0.0.1:3000 in a web browser to access the demo.

### Windows

First, ensure [node-gyp](https://github.com/nodejs/node-gyp) is installed and configured correctly, then run the following commands in your terminal:

```bash
yarn
yarn setup
yarn start      # Run this in its own terminal
yarn run watch  # Run this in its own terminal
```

Then open http://127.0.0.1:3000 in a web browser to access the demo.

*Note: Do not use ConEmu, as it seems to break the demo for some reason.*

### Development Container

If you have Docker and VS Code installed you can open an xterm.js development container without needing to install node and the other build dependencies, just install the [Remote Containers extension](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-containers), open the folder and then reopen the folder via the notification. Once the window is initialized run the following in the integrated terminal:

```bash
yarn
yarn setup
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

### Unit tests

Unit tests are run with `yarn test-unit`:

```sh
# All unit tests
yarn test-unit

# Absolute file path
yarn test-unit out-esbuild/browser/Terminal.test.js

# Filter by wildcard
yarn test-unit out-esbuild/**/Terminal.test.js

# Specific addon unit tests tests
yarn test-unit addons/addon-image/out-esbuild/*.test.js

# Multiple files
yarn test-unit out-esbuild/**/Terminal.test.js out-esbuild/**/InputHandler.test.js
```

These use mocha to run all `.test.js` files within the esbuild output (`out-esbuild/`).

### Integration tests

Integration tests are run with `yarn test-integration`:

```sh
# All integration tests
yarn test-integration

# Core integration tests
yarn test-integration --suite=core

# Specific addon integration tests
yarn test-integration --suite=addon-search
```

These use `@playwright/test` to run all tests within the esbuild test output (`out-esbuild-test/`).

## Architecture

### Layering

The project uses a layered architecture similar to [VS Code's](https://github.com/microsoft/vscode/wiki/Source-Code-Organization#layers) where the project is split into 3 modules:

- `common`: The lowest level module, it can run in either a browser or a node.js environment and does not depend on anything.
- `browser`: Can run only in a browser environment and depends on `common`, the `public` directory contains the API for `xterm`
- `headless`: Depends on `common`, the `public` directory contains the API for `xterm-headless`

Any `public` directory contains code that implements the _public API_, for example [`browser/public/Terminal.ts`](https://github.com/xtermjs/xterm.js/blob/master/src/browser/public/Terminal.ts) implements an API façade by wrapping internal objects from `browser` and `common` the wraps the objects in `browser`. It is not recommended for any xterm.js embedder to touch the internal objects (_private API_) as what they do and whether they even exist is not guaranteed and could change, even across patch versions.

### Dependency injection

Dependency injection in xterm.js is implemented using a simplified version of that used in VS Code. To use it decorations are used, here is an example of injecting `IBufferService` into a constructor:

```ts
class Example {
  constructor(
    @IBufferService bufferService: IBufferService
  ) {
  }
}
```

In order for DI to work this class must be created using the `IInstantiationService`:

```ts
const example = instantiationService.createInstance(Example);
```

To implement a new service it must contain a `serviceBrand` property and then be registered to the `IInstantiationService`:

```ts
interface IExampleService {
  serviceBrand: undefined;
}
class ExampleServiceImpl implements IExampleService {
  public serviceBrand: undefined;
}

const exampleServiceImpl = new ExampleServiceImpl();
this._instantiationService.setService(IExampleService, exampleServiceImpl);
```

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
# Welcome to the Rebel browser!

Rebel aims to be an easily brandable fork of Chromium.

To brand Chromium today, there are thousands of source and build configuration changes to be made. Rebel's goal is to serve as an intermediate fork of Chromium, allowing downstream forks to create a fully branded browser with only a handful of build arguments.

## Building Rebel

Building Rebel works much the same as building upstream Chromium, as outlined in [//docs](https://github.com/RebelBrowser/rebel/blob/-/docs/README.md).

Rebel, however, has an extra build dependency upon [Node.js](https://nodejs.org/en/download/). Rebel's New Tab Page is a [React](https://reactjs.org/) application. The repository for the New Tab Page is synced as a third-party dependency and built as a `gclient` hook, which requires `Node.js`.

Further, instead of cloning Google's `depot_tools` repository, clone the fork of `depot_tools` from the Rebel repository. Then use that fork to `fetch` Rebel:

```bash
mkdir rebel && cd rebel
git clone https://github.com/RebelBrowser/depot_tools

# Add /path/to/rebel/depot_tools to your $PATH.

fetch rebel
```

The invocation to `fetch` will take some time to complete, as it also syncs third-party dependencies. Once complete, Rebel may be compiled similar to upstream Chromium with `autoninja`. A platform-agnostic `rebel` target has been added to build the `chrome` target and Rebel tests.

```bash
cd src
gn args out/Default # See your platform's build instructions in //docs for applicable build arguments.
autoninja -C out/Default rebel
```

## Branding

Rebranding of the Rebel browser is performed through `GN` arguments, all of which are listed in the [//rebel/rebel.gni](https://github.com/RebelBrowser/rebel/blob/-/rebel/rebel.gni) configuration file. These may be overridden via `args.gn` or any other valid `GN` argument method.
**NOTE: this describes the new, WIP build, not the current way to do things!**

# Development guide

Dropflow uses [Bun](https://bun.sh) for package management.

```
bun install
```

If you want to change C/C++, you'll also need to install [Zig 0.14](https://ziglang.org/download/).

## Developing locally

The following commands work out of the `src/` directory. Each one of them is a single command: no build step is necessary.

#### Check types and output to `dist/`

```
bun run tsc
```

#### Start a live playground server

```
bun run playground
```

#### Run the tests

```
bun run test
```

#### Run the tests with watch mode enabled

```
bun run test:watch
```

#### Run an example (output goes in the same directory)

```bash
bun --condition=typescript examples/rtl-1.ts
```

## The dist folder

Dropflow is distributed to NPM with JS and .d.ts files in the dist folder. To run tests before publishing or to debug any issues that might arise from this slightly different transformation, use the following commands.

#### Run the tests from the `dist` folder (JS)

```
bun run test:dist
```

#### Run an example from the `dist` folder (JS)

```bash
bun --condition=typescript dist/examples/rtl-1.js
```

## Changing other types of files

The other 3 types of files are run more rarely, so their output is tracked in git for convenience, and they're only run as needed.

#### CSS parser

Outputs `dist/src/parse-css.js` from the `.pegjs` file.

```
bun run buildcssparser
```

#### Generated files

Use `gen.js` to update files in `gen/`. These are Unicode tries and various character databases. To see available commands, run:

```
bun gen.js help
```

#### C/C++ dependencies

Make sure you're using Zig 0.14. This outputs `dist/dropflow.wasm` from `src/dropflow.cc`, `gen/*.cc`, `gen/*.c`, and the dependencies in `build.zig.zon`.

```
zig build
```
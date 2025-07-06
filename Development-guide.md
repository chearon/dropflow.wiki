**NOTE: this describes the new, WIP build, not the current way to do things!**

# Local development

Dropflow uses [Bun](https://bun.sh) for package management.

```
bun install
```

If you want to change C/C++, you'll also need to install [Zig 0.14](https://ziglang.org/download/).

## Making changes

This describes a typical terminal setup for making changes and getting quick feedback.

#### TypesScript files (terminal 1)

Outputs `dist/src/**/*.js` and `dist/examples/**/*.js` from their associated `*.ts` files.

```
bunx tsc --watch
```

#### Tests (terminal 2)

TODO This actually doesn't work yet: https://github.com/mochajs/mocha/issues/4374. Need to migrate to Jest or something.

```
bunx mocha --watch test/ci.js
```

#### Playground (terminal 2 or 3)

```
bunx vite
```

## Changing other types of files

The other 3 types of files are run more rarely, so their output is tracked in git for convenience, and they're only run as needed.


#### CSS parser

Outputs `dist/src/parse-css.js` from the `.pegjs` file.

```
bunx peggy --format es src/parse-css.pegjs -o dist/src/parse-css.js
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

# Publishing

The files that are distributed in NPM consist of the .js files, .d.ts files, and dropflow.wasm. To direct `tsc` to do that, the command is:

```
bunx tsc -p tsconfig.npm.json
```
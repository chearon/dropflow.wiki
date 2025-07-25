**NOTE: this describes the new, WIP build, not the current way to do things!**

Dropflow uses [Bun](https://bun.sh) for package management.

```
bun install
```

If you want to change C/C++, you'll also need to install [Zig 0.14](https://ziglang.org/download/).

## Developing locally

You can use a single command to run tests, run the examples, or the load the playground website. TypeScript files in `src` are loaded directly

<table>
  <th> Command <th> What is it <th> Notes
  <tr>
<td>

```
bun run tsc
```

</td>
<td>Checks types and outputs to <code>dist</code></td>
<td></td>
</tr>

  <tr>
<td>

```
bun run playground
```

</td>
<td>Starts the playground server</td>
<td></td>
</tr>

  <tr>
<td>

```
bun run test
```

</td>
<td>Runs the tests</td>
<td></td>
</tr>
<tr>
<td>

```
bun run test:watch
```

</td>
<td>Runs the tests with watch mode enabled</td>
<td></td>
</tr>
<tr>
<td>

```bash
bun --condition=typescript examples/rtl-1.ts
```

</td>
<td>Runs an example</td>
<td> Resulting files are output in the same directory (<code>examples</code>).</td>
</tr>
</table>


## The dist folder

Dropflow is distributed to NPM with JS and .d.ts files in the dist folder. To run tests before publishing or to debug any issues that might arise from this slightly different transformation, use the following commands.

<table>
  <th> Command <th> What is it <th> Notes
  <tr>
<td>

```
bun run test:dist
```

</td>
<td>Runs the tests, but using the <code>dist</colder> folder (JS)</td>
<td></td>
</tr>
<tr>
<td>

```bash
bun --condition=typescript dist/examples/rtl-1.js
```

</td>
<td>Runs an example, but using the <code>dist</code> folder</td>
<td>Resulting files go in <code>dist/examples</code>.</td>
</tr>
</table>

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
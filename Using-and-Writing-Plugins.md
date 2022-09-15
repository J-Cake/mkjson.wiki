Recently, `mkjson` was rewritten around a plugin architecture, allowing scripts and extensions to enable various features to `mkjson` which can be used to conveniently load and unload functionality. The most notable of these are the `json` and `js` plugins, which represent the different types of makefile `mkjson` understands by default. 

A plugin is an ES6 module.

## Exportable Symbols

|Symbol|Description|
|---|---|
|```loadMakefile(...)```|Uses the hint given to find and parse a list of targets. The function can `throw` values to indicate invalid hints or miscellaneous errors to the user.|
|```createGlob(...)```|Parses the given glob string|

## Importable Symbols

|Symbol|Description|
|---|---|
|```registerScheme(...)```|Allows plugins to indicate they implement support for a specified scheme. For instance the `http` plugin registers the `http` scheme to fetch and load resources over the internet.|
|```core```|A map of all the functions used internally. Plugins can use and/or overwrite these to adjust `mkjson`'s behaviour.|

# Writing plugins

The default plugins included in `mkjson` are like `mkjson` written in TypeScript, and bundled with `esbuild` at compile-time. 

All functionality used in `mkjson` can be imported and used throughout a plugin.

```typescript
import * as mkjson from '@j-cake/mkjson';
// ...
```

If you intend to define a custom makefile loading system, you'll need to define your functions in exportable ways. 

## Example

Let's write a dummy plugin, which allows you to use the `test` scheme for fetching files and file info.

```typescript
import {core as mkjson} from '@j-cake/mkjson';

mkjson.registerScheme('test:', {
  async getMTime(hint: string) {
    return Date.now() - 3_600_000; // an hour ago
  },
  async getSize(hint: string) {
    return 12_000_000;
  },

  fetch(path: string, encoding?: mkjson.Plugin.API.Encoding): Promise<string | Buffer> { // You can refine this function definition with overloads, to be more accurate about encodings versus plain buffers etc.
    return Promise.resolve(Buffer.from('Hello World!'));
  }

  async* lsDir(hint: string): AsyncGenerator<string> {
    yield "/file1";
    yield "/file2";
    yield "/dir/file3";
  }
});
```

The makefile can now use `test:/file1`, `test:/file2`, etc.

### Building

I generally use TypeScript and ESBuild to generate bundles for me. I'll use the following to generate the build:

```bash
pnpm exec tsc -p tsconfig.json
pnpm exec esbuild ./plugins/test.ts --outfile=build/plugin_test.js --bundle --sourcemap --format=esm --platform=node --external:@j-cake/mkjson
```

## Loading plugins

A plugin is loaded in one of two ways; By specifying explicitly to load it, or by loading it as a _default plugin_. By specifying the `--load-plugin` option upon `mkjson`'s invocation, the plugin is loaded and ready to be used. 

```bash
mkjson --load-plugin <Your Project>/build/plugin_test.js
```

Do note that the order in which the flags are specified matters. Plugins and makefiles are loaded in the order in which they are specified. Meaning if you load the `http` plugin **after** specifying a makefile which depends on it, you'll receive errors:

```json5
{
  targest: {
    'http://localhost:1920/file1.js': {
      // ...
    }
  }
}
```
```bash
mkjson -m makefile.json5 --load-plugin http.js http://localhost:1920/file1.js
Invalid scheme http:
```

A default plugins is loaded from `mkjson`'s package.json. You can open it from inside your `node_modules` directory, by placing a path to your build output. 

```json5
{
  "name": "@j-cake/mkjson",
  // ...
  "plugins": ["./fs.js", "./http.js", "./json.js", "./js.js", "./glob.js", "<Your Project>/build/plugin_test.js"],
  // ...
}
```

> Plugins are loaded using NodeJS's `async import()` module system, meaning files are referenced from the directory `mkjson` is installed in. Hence it is recommended to use absolute paths to load plugins. 

By running `mkjson` with `--log-level debug`, you'll see a load of output indicating that your plugin has loaded successfully. You can now load files using the `test` scheme. 

```bash
pnpm exec mkjson --log-level debug -m makefile.json5 test:/file1
```

In future, you'll be able to load plugins through the command-line, or through JSON or JS makefiles.
`mkjson` is designed to support various formats. One of these is a plain JavaScript file, allowing you to interface with your build tools through a scripted API, such as `esbuild`. The most common functionality is available simply by importing `mkjson` into a file.

```TypeScript
import target, * as mkjson from '@j-cake/mkjson';
```

The `target` function defines a target which is similar in function to specifying a value on the `targets` map in a JSON makefile. It accepts a glob string and a `Rule` object. Like in JSON makefiles, Rules are simply a list of properties relating to the run step. These can be passed as a single object, or separated into a dedicated callback function and a map of options. 


```TypeScript
import target from '@j-cake/mkjson`;

target('#/index.js', function () {
  console.log('building #/index.js');
}, {
  dependencies: ['#/src/*.ts']
});

target('#/cli.js', {
  dependencies: ['#/src/cli.ts'],
  run() {
    console.log('Building #/cli.js');
  }
});
```

If the `run` function return `false`, `Promise<false>` or throws an exception, it is considered to have failed. Otherwise, the result is `await`ed, then ignored. 

There also exists a convenience `shell` function which you can use instead of a `run` step, which executes its argument as a shell. 

```typescript
import target, {shell} from '@j-cake/mkjson`;

target('#/index.js', shell(`echo hi`), { dependencies: ['#/src/*.ts'] });
```

## Security concerns

It should be noted that JS makefiles are just NodeJS scripts, meaning they have full access to all NodeJS APIs. Don't blindly trust them. To ensure your security, you can remove the `./js.js` plugin from the list of plugins loaded by default by `mkjson`. 
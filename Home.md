## Test Package Locally

To test this package locally, use `npm link` which creates a symlink from the global npm package repository to the local project folder:

```
npm link
```

Terminal will output something like this:

```
C:\Program Files\nodejs\node_modules\exit-intent-quattro -> C:\Users\{User}\projects\exit-intent-quattro
```

That's essentially equivalent to to installing a package globally with `npm install -g`.

Now the package can be imported into another project like this:

```
import exitIntent from 'exit-intent-quattro';
```

## Publish to npm

Use macOS or WSL on Windows, as Windows proper doesn't support `cp` command in `postbuild` script.
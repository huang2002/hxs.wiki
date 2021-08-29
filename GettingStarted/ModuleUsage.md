# Module Usage

`hxs` provides a module system similar to *Node.js*,
which enables you to split your code into separate files(modules).

Each file is considered a module
and modules can interact with each other
using the built-in functions listed below.

## export

> export(exports)

`export` accepts a dict as exports
and makes them accessible to other modules.

## getExports

> getExports()

`getExports` returns the dict that contains all the exports of current module.
You can also modify this dict to control the module exports.

## import

> import(path)

`import` accepts a path relative to current file
and returns the exports dict of that module.

Once a module(file) is executed,
its exports dict will be cached
and further imports will directly get the cache.
That means each module(file) will be executed only once
and all the imports share the same exports dict.

## Notes

The module functionalities are restricted by default
and the implementation of `import` depends on runtime environment.
To enable it in command line, use `--module` or `-m` flag.
To check whether module functionalities are available,
use `exist(#import)`, which returns `true` when `import` is available.

## Example

Given `foo.hxs`:

```txt
exports = getExports();

"Store target in the exports dict
 so that external modules can modify it.";
set(exports, #target, 'world');

export({
    #speak -> @() {
        print('hello, ', exports.target, '!');
    },
});
```

And `bar.hxs`: (in the same dictionary)

```txt
foo = import('./foo.hxs');
set(foo, #target, 'hxs');
foo.speak();
```

Then in command line:

```bash
$ hxs exec bar.hxs --module # or -m
hello, hxs!
```

# mkjson

> The make-like build tool that lives in your `package.json`.

#### The what, The why, The how.

Mkjson (mkjson, MKJSON, MkJson ... any of the above) is a make-like build tool that allows you to efficiently and incrementally build changes into your program, by only updating what needs updating. Using heuristics like file modification time, `mkjson` can detect when components need rebuilding, and only rebuilds what needs to be rebuilt, saving you and your team vast amounts of time. 

## Why?

Similar (more mature) tools such as GNU Make, can receive a dependency graph of a project and adhere to the goals outlined above. Unlike `mkjson` however, GNU Make uses a somewhat custom shell-syntax derivative to specify and annotate the dependency graph. For those who are either unfamiliar with the exact flavour of shell syntax or prefer stricter syntax, `mkjson` is the tool for you. Additionally, `mkjson` can be installed system-wide or per-project through package managers like NPM or yarn. 

`mkjson` is designed from the ground up to work without shell syntax at all, but has the facilities to use contain shell or command syntax at the discretion of the [loader](/loader.md). It is simple, fast and modular, allowing you to add features, or filetypes to your heart's content. 

## Quick Runthrough:

```
$ mkjson [options] [...artifacts]

Options:
  -m, --makefile <Path>                        Location of the makefile
  --log-level    <err, info, verbose, debug>   Specifies how the level of output
  --load-plugin  <Path>                        Loads a plugin
  -B -f --force                                Run the build step regardless of circumstances
```

For a comprehensive list of options, see [Options](/options.md)
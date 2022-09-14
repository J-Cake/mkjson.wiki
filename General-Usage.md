# General vocabulary

|Term|Usage|
|----|-----|
|_Makefile_|used to mean any file which is used by `mkjson` to gain an understanding of the project's structure. It is the file in which you specify dependencies of others, etc.|
|_Target_|A string which defines a pattern for finding a file or resource on the system|
|_Rule_|The list of properties which apply to a given target|
|_Artifact_|The actual file being described (accounting for things like globbing or relative paths etc) either as a dependency or result of a build|
|_Glob_|A string which represents one or many (or none) files or resources through a pattern|

# A few things to note:

* A makefile will define a list of targets. Depending on the format the makefile is in, this will be accomplished in various ways. In this guide we'll assume you're using a JSON5-style makefile in a file called `makefile.json5`, at the root of your project. 

* `mkjson` is still young, so potentially a bit buggy. Please be patient - I'd love some contributions. 

# Makefile structure

When using JSON makefiles, the targets must be defined in the `targets` map just inside the root object. 

```json5
{
  targets: {
    // ...
  }
}
```

This is to stop collisions with `package.json` properties and for extra clarity when defining targets. All examples in this guide will be placed inside this map, to cut down on boilerplate code. 

## Targets

* A target can be defined by using a glob string as a key in the `targets` map. 
* Glob strings don't necessarily have to contain globbing characters.
* Multiple targets can be defined by semicolon-separating them.
* `*` refers to any file in the current directory including subdirectories
* `+` refers to only files in the current directory, not including subdirectories
* `?` refers to a singular character which may be optional (analogous to the `?` operator in Perl-like Regular Expressions)

```json5
'*.js;*.cjs;*.mjs': {}
```

* Absolute paths are read from root (`/`)
* Paths with leading `~/` are resolved from the home directory
* Paths with a leading `#/` resolve from the directory the makefile is located in
* Everything else is a relative path from the present-working-directory.

## Rules

None of the options listed below are required, but for the rule to be useful, either `dependencies` or `run` should be defined.

|Property|TypeScript Type|Function|
|---|---|---|
|`dependencies`|`string[]`|Lists each **target** the rule depends on|
|`orderOnly`|`string[]`|Lists each **order-only target** the rule depends on. [See order-only](/order-only)|
|`run`|`string\|string[]`|List of shell commands to be run as the run-step|
|`phony`|`boolean`|True if the target does not represent a real file (the name is being used for an action or description)|
|`cwd`|`string`|The directory from which the run-step should be executed (only applicable to shell-environments)|
|`env`|`Record<string, string>`|A map of values which will be used to pass values to and from the run-step|

### Properties specific to JSON makefiles

|Property|TypeScript Type|Function|Default|
|---|---|---|---|
|`parallel`|`boolean`|If true, makes each value in the `run` array run in parallel|`false`|
|`isolate`|`boolean`|If true, the individual `run` steps will run in separate shells|`true`|

# Style Guides and Conventions

* I generally like to separate my makefile from my `package.json` when there's more than around 20 lines of targets and rules, otherwise merge away!
* I always use 4-space indentation (contrary to the examples here)
* I use double-quotes for things like code and shell scripts, single quotes for simple strings, and file and glob strings, and if possible no quotes at all for PHONY targets or non-file keys, such as `run`

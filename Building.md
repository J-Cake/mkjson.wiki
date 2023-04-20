Building `mkjson` is not super difficult - there's a few steps involved, but nothing extreme. To build it yourself, you'll need a few things:

* NodeJS (obviously)
* Any NodeJS package manager - I like [pnpm](https://pnpm.io/)
* [Rust](https://rustup.rs/)
* Around 300MiB of writable disk space (_insert `node_modules` memes here_)

> The final build is only around 10MiB in size. Nothing too extreme.

Once you have all the tools installed, confirm they work with the following commands.
If no errors appear, everything should be in order.

```bash
cd /opt/jcake/mkjson
node -v
pnpm -v
rustc --version
cargo -v
```

## 1. Cloning

```bash
cd /opt/jcake/mkjson
git clone https://github.com/J-Cake/mkjson /opt/jcake/mkjson
```

## 2. Dependencies

There are several sets of dependencies which need to be accounted for. The first two are required.
1. `#/`
2. `#/src/plugins/lsdir`
3. `#/test`

```bash
cd /opt/jcake/mkjson
pnpm install
pnpm link ./src/plugins/lsdir
cd src/plugins/lsdir
pnpm install
cargo update
cd ../../../test
pnpm install
```

## 3. `ls_dir`

Next, compile the `ls_dir` module

```bash
cd /opt/jcake/mkjson/src/plugins/lsdir
pnpm build
```

## 4. Core

Finally, we compile the core and each plugin in one step

```bash
cd /opt/jcake/mkjson
pnpm exec tsc -p tsconfig.json # note this step is not optional
pnpm build
```

## 5. Using `mkjson`

Mkjson should now be ready to be used. 

You can add it to your `PATH` with 
```bash
cd /opt/jcake/mkjson
pnpm link ./build
```
or I typically like to alias it:
```bash
cd /opt/jcake/mkjson
alias mkjson=$(pnpm exec which mkjson)
```
and use it anywhere in the shell session. 

To use it globally, add the alias to your `.bashrc` file.

Alternatively, link the `#/build/run.js` file into your local bin directory:

```bash
cd /opt/jcake/mkjson
sudo ln -sf build/run.js /usr/bin/mkjson
```

You can test your build with `mkjson -v`. If all goes well, you'll get the version number. 

## TL;DR - The full build script (assumes all dependencies are met)

```bash
git clone https://github.com/J-Cake/mkjson /opt/$USER/mkjson
cd /opt/$USER/mkjson
pnpm install
pnpm link ./src/plugins/lsdir
cd test
pnpm install
cd ../src/plugins/lsdir
pnpm install
cargo update
pnpm build
cd ../../../
pnpm exec tsc -p tsconfig.json
pnpm build
pnpm link ./build
echo alias mkjson=$(pwd)/node_modules/.bin/mkjson >> ~/.bash_aliases
```

## Building on Windows

Building on Windows is still not stable yet, as Windows offers some nuances over Linux which mkjson wasn't written to handle, hence is not recommended. If however you need to, it is possible. 

> **Note:** mkjson's buildprocess requires the privilege to create symbolic links. This is not granted to standard users by default for security reasons. If you find yourself needing to build mkjson as a standard user, you may either:
> 1. Request from your administrator the temporary rights to do so (recommended)
> 2. Use an administrator account (not recommended)
> 3. Modify the build script to copy files rather than link them (instructions below) - not recommended as unexpected issues arise when invoking mkjson.

### Granting permissions

Permissions to create symlinks can be given from any administrator account.
1. Run `secpol.msc` as administrator.
2. Navigate to `Local Policies\User Rights Assignment\Create symbolic`.
3. Add user.
4. Type in the username into the box below and click `search`.
5. Once the user has been found, click okay, and close all remaining prompts. 
6. Log out the user or restart the machine.

> **Note:** This permission is only required during mkjson builds, and should be disabled completely once finished. 

### Modifying the build script if necessary

The build script creates symbolic links between files which are used during development and production and should not change between deployments. The files are linked in case a change is made to one, and the build system doesn't adequately reflect this. However, if taken care of properly, this can be replaced with a simple copy operation. 

There are a total of 4 calls to `mklink`. These need to be replaced with the corresponding calls to `copy` or `xcopy`.

### Building

mkjson will build the same way it does on Linux, `npm build`. Be sure that the configured shell in npm is set to `cmd.exe` (powershell doesn't work yet).

mkjson can be build using cygwin, by setting the `ComSpec` environment variable to `C:\cygwin64\bin\bash.exe` (or the corresponding path to bash, or desired shell). The build script should automatically detect this and build accordingly.
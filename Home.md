# Link to the libamtrack core library

* shallow copy of `master` branch from https://github.com/libamtrack/library
* configuration https://github.com/libamtrack/web/blob/master/.gitmodules
* dependabot updating the link weekly: https://github.com/libamtrack/web/blob/master/.github/dependabot.yml#L10

In order to bump the link manually follow these steps:

Check what is the current version and compare it with https://github.com/libamtrack/library
```bash
cd library
git log
```

Pull the newest version. This needs to be done while being inside `library` directory, in order to get the newest version of the submodule repo.
If you type `git pull` in the main directory only the main repo will be updated.
```bash
git pull
```

Push the changes to the remote repo:
```bash
cd ..
git add library
git commit -m "submodule bump"
git push
```

# Deployment on gitpod

GSL static libraries should be already compiled (their compilation is time-consuming) and copied to `library/distributions/JavaScript/`.
There is no need to recompile them every time.

Set up emsdk:
```bash
source $HOME/emsdk/emsdk_env.sh
emcc --version
```

Compile wasm files:
```bash
```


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
cd library/distributions/JavaScript && GSL_INCLUDE_DIRS=$HOME/usr/include GSL_LIBRARY=$HOME/usr/lib/libgsl.a GSL_CBLAS_LIBRARY=$HOME/usr/lib/libgslcblas.a  ./compile_to_js.sh && cd -
```

Copy generated files into the proper place:
```bash
cp library/distributions/JavaScript/output/libat.wasm src/
cp library/distributions/JavaScript/output/libat.js src/
mkdir -p src/static/js
cp library/distributions/JavaScript/output/libat.wasm src/static/js/
cp library/distributions/JavaScript/output/libat.js src/static/js/
```

Compile NPM modules and start the server:
```bash
npm install
npm run start
```
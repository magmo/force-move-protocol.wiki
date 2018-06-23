We want to use ECMAScript in our packages.
In order for this to be ok as a node module, the code needs to be transpiled to CommonJS.
There are two options:
1. We transpile it prior to publishing with [babel](https://babeljs.io/).
2. We use ESM, which transpiles on-the-fly, with a minimal performance hit (according to Martin).

We ran into trouble trying option 2, so we're going with 1 for now.

# [Babel is a JavaScript compiler](https://babeljs.io/docs/en#babel-is-a-javascript-compiler)
>Babel is a toolchain that is mainly used to convert ECMAScript 2015+ code into a backwards compatible version of JavaScript in old browsers or environments.

This means we get to use fancy EMScript features in our libraries, without requiring that our users need an EMScript-compatible environment.

Check out [this post](https://medium.com/@jcse/clearing-up-the-babel-6-ecosystem-c7678a314bf3) for an overview of the toolchain.

## babel-polyfill or babel-runtime?

This [stack-overflow answer](https://stackoverflow.com/questions/47255455/babel-polyfill-vs-babel-plugins) has a quick overview of the difference between `babel-polyfill` and `babel-runtime`.
This is covered in the above blogpost as well.

# Lerna
As we've split our force-move-games project into packages, we're using [lerna](https://github.com/lerna/lerna) to manage it.
The docs are great.
The short of it is that `lerna bootstrap` will:
1. `npm install` all external dependencies of each package.
2. Symlink together all Lerna packages that are dependencies of each other.
3. `npm run prepublish` in all bootstrapped packages.
4. `npm run prepare` in all bootstrapped packages.

We can therefore add `"prepare": "./node_modules/.bin/babel src --out-dir lib"` to the `"scripts"` field of `package.json`.
When we run `lerna bootstrap`, it will then transpile our `src` code into the `lib` directory, which is ignored by git.
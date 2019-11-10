## WCT

## Jest
ES6 style imports won't work with Jest out of the box.
Babel is needed to transpile the sources. As this transformation should only be done during running the tests, add the following `.babelrc` in the sources root.

`
{
    "env": {
      "test": {
        "plugins": ["@babel/plugin-transform-modules-commonjs"]
      }
    }
  }
`

Additionally we need to install the following packages
`@babel/core @babel/plugin-transform-modules-commonjs @babel/preset-env babel-jest jest`
## Overview

Creating this project with Vue.js may seem unnecessary as [Vue CLI 3](https://cli.vuejs.org) is already a great way to start a new Vue.js development project. But becomes it is all pre-packaged, Vue CLI 3 is not all that easy to use if you want to introduce major new elements, such as Bootstrap 4 and Gulp 4. Unsurprisingly, adding these elements to this project created some complexities.

### Upgrading to Babel 7

This project's Babel branch installs Babel 6 modules but to use Webpack 4, I wanted to switch to [Babel 7](https://babeljs.io/blog/2018/08/27/7.0.0), which is the current stable release. Babel modules are version-dependent so in making the switch was a persistent error, I encountered a tenacious error:

```
Error: Requires Babel "^7.0.0-0", but was loaded with "6.26.3". If you are sure you have a compatible version of @babel/core, it is likely that something in your build process is loading the wrong version. Inspect the stack trace of this error to look for the first entry that doesn't mention "@babel/core" or "babel-core" to see what is calling Babel.
```

To fix this, I ran [babel-upgrade](https://github.com/babel/babel-upgrade) which will fix both the `.babelrc` file and all Babel node modules that are listed as dependencies. The fix that was necessary to remove this error in this case turned out to be --

```
+    "@babel/register": "^7.0.0",
-    "babel-register": "^6.26.0",
```
To make sure Babel and Gulp played nicely together, I also installed the `gulp-babel ^8.0.0` module.

### Adding Webpack

As noted in the "Short and Simple Guide" article:

> "If you want to run modern JavaScript in the browser, Babel on its own is not enough, you also need to bundle the code. Webpack is the perfect tool for this."

[Webpack-dev-server](https://www.npmjs.com/package/webpack-dev-server) lets you take the bundled code and run it in a dev server, but of course, it requires adding Webpack 4. Like Babel, using Webpack means installing multiple node modules; in this case, webpack, webpack-dev-server and webpack-stream. 

The changes to Babel and the addition of Webpack 4 caused some error messages I did not fully understand. Failing all else, I did this at least once and it seemed to help😉:

```
$ rm -rf node_modules/
$ npm cache clean
$ npm install
``` 
### Adding VueJS

After some trial and error, I found these node modules to be required to get this working:

```
    "vue": "^2.5.22",
    "vue-hot-reload-api": "^2.3.1",
    "vue-html-loader": "^1.2.4",
    "vue-loader": "^15.5.1",
    "vue-resource": "^1.5.1",
    "vue-router": "^3.0.2",
    "vue-template-compiler": "^2.5.22",
```

#### Sources

[A Short and Simple Guide to Babel](https://flaviocopes.com/babel/)

[Getting started with Vue, Webpack 4 & Babel 7](https://itnext.io/getting-started-with-vue-webpack-4-babel-edd3e577421e)
## Overview

Creating this project with Vue.js may seem unnecessary as [Vue CLI 3](https://cli.vuejs.org) is already a great way to start a new Vue.js development project. But because it all comes pre-packaged, Vue CLI 3 is not that easy to use if you want to introduce other major elements, such as Bootstrap 4 and Gulp 4. Unsurprisingly, adding them to this project created some complexities.

### Upgrading to Babel 7

The Babel branch installed Babel 6 but to use Webpack 4, I wanted to switch to the current stable release, [Babel 7](https://babeljs.io/blog/2018/08/27/7.0.0). Babel modules are version-dependent so making the switch will throw errors like this one if not all are aligned:

```
Error: Requires Babel "^7.0.0-0", but was loaded with "6.26.3". If you are sure you have a compatible version of @babel/core, it is likely that something in your build process is loading the wrong version. 
```

To fix this, I ran [babel-upgrade](https://github.com/babel/babel-upgrade) which fixed both the `.babelrc` file and aligned the required Babel 7 module dependencies. Also, to run Babel and Gulp in the same project, install `gulp-babel ^8.0.0`.

### Adding Webpack

As noted in the "Short and Simple Guide" article:

> "If you want to run modern JavaScript in the browser, Babel on its own is not enough, you also need to bundle the code. Webpack is the perfect tool for this."

[Webpack-dev-server](https://www.npmjs.com/package/webpack-dev-server) takes the bundled code and can run it through the Webpack dev server. Like Babel, Webpack requires multiple modules; in this case, `webpack`, `webpack-dev-server` and `webpack-stream`. 

But by updating Babel and adding Webpack 4, I ended up seeing various error messages I could not trace successfully so, when all else fails 😉:

```
$ rm -rf node_modules/
$ npm cache clean
$ npm install
``` 
### Adding VueJS

Install these node modules to get Vue working:

```
    "vue": "^2.5.22",
    "vue-hot-reload-api": "^2.3.1",
    "vue-html-loader": "^1.2.4",
    "vue-loader": "^15.5.1",
    "vue-resource": "^1.5.1",
    "vue-router": "^3.0.2",
    "vue-template-compiler": "^2.5.22",
```

Also add some Vue components in the `src/components` subfolder that will be loaded via `src/main.js`. The `App.vue` component imports and exports the navbar from `src/components/Navbar.vue.` 

#### Sources

[A Short and Simple Guide to Babel](https://flaviocopes.com/babel/)

[Getting started with Vue, Webpack 4 & Babel 7](https://itnext.io/getting-started-with-vue-webpack-4-babel-edd3e577421e)
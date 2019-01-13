## Project branches

This project is designed to walk through a Gulp 4-VueJS-Sass project through a series of branches.

> **master** - merge all branches  
> **babel** - ES6+ support  
> **styles** - [Sass](https://sass-lang.com/) (CSS preprocessor) and [Bootstrap 4 CSS](https://getbootstrap.com/docs/4.0/getting-started/theming/#importing) using built-in Sass variable 
> **vuejs** - [VueJS](https://vuejs.org/) ("The Progressive JavaScript Framework") and [Bootstrap 4 Javascript](https://getbootstrap.com/docs/4.2/getting-started/javascript/)  
> **devapp** - Dev server with live reloading using [Webpack-dev-server](https://www.npmjs.com/package/webpack-dev-server) (future)  

### This branch: babel

To write the gulpfile in es6, and thus use the import command rather than require(), let's add [Babel](https://babeljs.io) to the project. As noted in [its docs](https://babeljs.io/docs/en/), "Babel is a toolchain that is mainly used to convert ECMAScript 2015+ code into a backwards compatible version of JavaScript in current and older browsers or environments." 

`$ npm install babel-cli babel-core babel-preset-env`

See [this article](https://stackoverflow.com/questions/31444350/is-it-possible-write-a-gulpfile-in-es6) for more information. Note that this step requires changing the name of the gulpfile to gulpfile.babel.js and the creation of a .babelrc file.

Now that we have Babel set up, and to shorten up our gulpfile, let's move our gulp processes out of the gulpfile and use an import statement to add them back in. To do this, create a `build-tasks` folder at root and take the examples of the gulp functions that we created on project setup (sayhey and messages) and move them there. 

Now we can easily import them into gulpfile.babel.js.

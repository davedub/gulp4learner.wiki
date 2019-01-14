### Adding Babel 6

To write the gulpfile in es6, and thus use the import command rather than require(), let's add [Babel](https://babeljs.io) to the project. As noted in [its docs](https://babeljs.io/docs/en/), "Babel is a toolchain that is mainly used to convert ECMAScript 2015+ code into a backwards compatible version of JavaScript in current and older browsers or environments." 

`$ npm install babel-cli babel-core babel-preset-env`

See [this article](https://stackoverflow.com/questions/31444350/is-it-possible-write-a-gulpfile-in-es6) for more information. Note that this step requires changing the name of the gulpfile to gulpfile.babel.js and the creation of a .babelrc file.

With Babel set up, let's also shorten up our gulpfile by creating separate Gulp function files and using an import statement to add them back into the gulpfile. Create a `build-tasks` folder at root and take the examples of the gulp functions created initially (`sayhey` and `messages`) and move them there. Now we can easily put them back into gulpfile.babel.js with `import` statements.

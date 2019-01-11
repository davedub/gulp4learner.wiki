This wiki will describe how this project progresses from branch to branch:

## Overview

I recently forked a [boilerplate web app](https://github.com/jh3y/gulp-boilerplate) that uses Gulp 4 which I wanted to adapt to a Vue project, but quickly noticed it looks a fair bit  different than a Gulp 3 project! Although [Webpack]() is now bundled into [Vue CLI 3](https://cli.vuejs.org/), as a task runner, Gulp is [still useful](https://vuejsfeed.com/blog/webpack-vs-gulp-a-comparison) as a "toolkit for automating painful or time-consuming tasks in your development workflow." So let's take a  look at setting up a Vue project with Gulp 4, which is now [the default version](https://medium.com/gulpjs/version-4-now-default-92c6cd4beb45).

> **master** - merge all branches  
> **babel** - add ES6+ support  
> **styles** - add [Sass](https://sass-lang.com/) (CSS preprocessor) and [Bootstrap 4 CSS](https://getbootstrap.com/docs/4.0/getting-started/theming/#importing) using built-in Sass variable 
> **scripts** - add: [VueJS](https://vuejs.org/) ("The Progressive JavaScript Framework") and [Bootstrap 4 Javascript](https://getbootstrap.com/docs/4.2/getting-started/javascript/) 
> **upandrunning** - add: Live reload, etc. (future)  

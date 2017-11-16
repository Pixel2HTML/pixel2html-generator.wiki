By default, Pixel2HTML Generator uses SASS as CSS Preprocessor, but let's say for example you want to use [LESS](http://lesscss.org/)

You must find the specific gulp related plugin, in this case [gulp-less](https://www.npmjs.com/package/gulp-less)

You now have to tweak the `main:styles` and `vendor:styles` gulp task  on `./gulp/tasks/styles.js` to fit your needs:

So we are going from this:

```js
gulp.task('main:styles', () =>
  gulp.src(config.project.cssMainFile)
    .pipe(when(!production, $.sourcemaps.init()))
    .pipe($.sass({importer: moduleImporter()}))
    .on('error', $.sass.logError)
    .pipe($.autoprefixer({
      browsers: config.browsers
    }))
    .pipe(when(production, $.groupCssMediaQueries()))
    .pipe(when(production, $.csscomb()))
    .pipe(when(!production, $.sourcemaps.write('./')))
    .pipe(gulp.dest(config.directories.dist.styles))

    .pipe(when(production, $.rename({suffix: '.min'})))
    .pipe(when(production, $.purifycss( config.purify, { info: true } )))
    .pipe(when(production, $.cssnano()))
    .pipe(when(production, gulp.dest(config.directories.dist.styles)))
)
```

To this:


```js
gulp.task('main:styles', () =>
  gulp.src(config.project.cssMainFile)
    .pipe(when(!production, $.sourcemaps.init()))
    .pipe($.less()).on('error', config.onError)
    .pipe($.autoprefixer({
      browsers: config.browsers
    }))
    .pipe(when(production, $.groupCssMediaQueries()))
    .pipe(when(production, $.csscomb()))
    .pipe(when(!production, $.sourcemaps.write('./')))
    .pipe(gulp.dest(config.directories.dist.styles))

    .pipe(when(production, $.rename({suffix: '.min'})))
    .pipe(when(production, $.purifycss( config.purify, { info: true } )))
    .pipe(when(production, $.cssnano()))
    .pipe(when(production, gulp.dest(config.directories.dist.styles)))
)
```

So the main difference is that we are changing `$.sass` to `$.less` and `onError` we now handle the error with `config.onError` this is to prevent the build to collapse on fail.

And that's it!

Repeat with `vendor:styles` and you're good to go.

If you still have questions feel free to let us know creating an issue.
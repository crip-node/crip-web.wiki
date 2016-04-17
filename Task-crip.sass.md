### crip.sass( name, file , [ output , outputFileName , watchlist , base ] )

##### name
Type: `string`

Task name for gulp output. Will be prefixed with `sass-`.

##### file
Type: `string`

Sass file, to be compiled.

##### output
Type: `string`

The path (output folder) to write files to.
By default is used configuration `css.sass.output` value (`./assets/build/css`).

##### outputFileName
Type: `string`

The name of the new file. By default will be used compiled file basename.

##### watchlist
Type: `string` or `array`

Glob or array of globs to watch changes.

##### base
Type: `string`

The place where patterns starting with / will be mounted onto `src` items.
By default is used configuration `css.sass.base` value (`./assets/src/sass`).

```js
var gulp = require('gulp'),
    cripweb = require('cripweb');

cripweb(gulp)(function (crip) {

    crip.sass('app-1', 'assets/src/sass/app.scss', 'assets/compiled-sass', 'file-name', '**/*.scss', 'assets/src/sass');
    // Will make available gulp tasks 'sass' and 'sass-app-1'
    // Will compile 'assets/src/sass/app.scss' file to 'assets/compiled-sass/file-name.css'
    // When watch task runs, it will watch 'assets/src/sass/**/*.scss' files and rerun this task on change event

    crip.config.set('css.sass', {output: 'assets/compiled-sass'})
        .sass('assets/src/sass/app.scss');
    // Will make available gulp task 'sass-app'
    // Will compile 'assets/src/sass/app.scss' file to 'assets/compiled-sass/app.css'
    // When watch task runs, it will watch 'assets/src/sass/app.scss' file and rerun this task on change event

});
```
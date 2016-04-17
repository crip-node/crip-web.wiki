### crip.styles( name, src , [ output , outputFileName , base ] )

##### name
Type: `string`

Task name for gulp output. Will be prefixed with `styles-`.

##### src
Type: `string` or `array`

Glob or array of globs to read.

##### output
Type: `string`

The path (output folder) to write files to.
By default is used configuration `css.output` value (`./assets/build/css`).

##### outputFileName
Type: `string`

The name of the new file. By default will be used `name` property without task prefix.

##### base
Type: `string`

The place where patterns starting with / will be mounted onto `src` items.
By default is used configuration `css.base` value (`./assets/src/css`).

```js
var gulp = require('gulp'),
    cripweb = require('cripweb');

cripweb(gulp)(function (crip) {

    crip.styles('app', ['index.css', '**/*.css'], 'assets/build', 'app-styles', 'assets/src/css');
    // Will make available gulp tasks 'styles' and 'styles-app'
    // Will concatenate and copy files 'assets/src/css/index.css' and 'assets/src/css/**/*.css' to 
    //  'assets/build/app-styles.css' and 'ssets/build/app-styles.min.css' files

    // If outputFileName is not presented, task name will be used for new file names:

    crip.styles('app-2', ['index.css', '**/*.css'], 'assets/build', 'assets/src/css');
    // Will make available gulp task 'styles-app-2'
    // Will concatenate and copy files 'assets/src/css/index.css' and 'assets/src/css/**/*.css' to 
    //  'assets/build/app-2.css' and 'ssets/build/app-2.min.css' files

});
```
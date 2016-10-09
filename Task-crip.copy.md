### crip.copy( taskName, globs [, outputPath [, prependPath ] ] )

##### taskName
Type: `string`

Task name for gulp output. Will be prefixed with `copy-` to be unique in gulp.

##### globs
Type: `string` or `array`

Glob or array of globs to read and listenned on watch-globs task.

##### outputPath
Type: `string`

The path (output folder) to write files to.
By default is used configuration `copy.otput` value (`{assetsDist}`).

##### prependPath
Type: `string`

The place where patterns starting with / will be mounted onto `globs` items.
By default is used configuration `copy.base` value (`empty string`).

```js
var gulp = require('gulp'),
    cripweb = require('cripweb');

cripweb(gulp)(function (crip) {

    crip.copy('build', ['vendor.js', 'core.js', 'app.js'], 'application/scripts', 'assets/build/js');
    // Will make available gulp tasks 'copy' and 'copy-build'
    // Will copy 'assets/build/js/vendor.js', 'assets/build/js/core.js' and 
    //  'assets/build/js/app.js' to './application/scripts/' folder

    crip.config.set('copy', {base: 'assets/src', output: 'assets/copy'});
    crip.copy('src-clone', 'css/**/*', crip.config.get('copy.output') + '/css'); 
    // Will make available gulp task 'copy-src-clone'
    // After this configuration change this task will copy all files and folders 
    //  from './assets/src/css/' to './assets/copy/css' folder
});
```
### crip.scripts( taskName, globs [ [, outputPath ] , outputFileName [, prependPath ] ] )

By Default uglify and sourcemaps are enabled. (For minified file versions sourcemaps are disabled and they may be used in production)

##### taskName
Type: `string`

Task name for gulp output. Will be prefixed with `scripts-`.

##### globs
Type: `string` or `array`

Glob or array of globs to read.

##### outputPath
Type: `string`

The path (output folder) to write files to.
By default is used configuration `js.output` value (`{assetsDist}\\js`).

##### outputFileName
Type: `string` or `boolean`

The name of concatenated file. By default/on 'true' value will be used `taskName` property without task prefix.
If file name is not presented or value is `false` - files will not be concanateted and will be copied and uglified.

##### prependPath
Type: `string`

The place where patterns starting with / will be mounted onto `globs` items.
By default is used configuration `js.base` value (`{assetsSrc}\\js`).

```js
var gulp = require('gulp'),
    cripweb = require('cripweb');

cripweb(gulp)(function (crip) {

    crip.scripts('build', ['components/*.js', 'index.js'], 'assets/build/js', 'app-scripts', 'assets/src/js');
    // Will make available gulp tasks 'scripts' and 'scripts-build'
    // Will concatenate and copy files 'assets/src/js/index.js' and 'assets/src/js/components/*.js' to 
    //  'assets/build/js/app-scripts.js' and 'assets/build/js/app-scripts.min.js' files

    // If outputFileName is presented as boolean, it is used af flag for concatenation:

    crip.scripts('build-3', ['root.js', 'index.js'], 'assets/build/js', false, 'assets/src/js');
    // Will make available gulp task 'scripts-build-3'
    // Will make copy of 'assets/src/js/root.js' and 'assets/src/js/index.js' files and its 
    //  minimized version in output folder:
    //    - 'assets/build/js/root.js' and 'assets/build/js/root.min.js'
    //    - 'assets/build/js/index.js' and 'assets/build/js/index.min.js'

    // If you already configured your scripts output and you no need to concatenate, 
    //  use output as concatenate flag:

    crip.config.set('js', {output: 'assets/build/js', uglify: {enabled: false}})
        .scripts('build-4', ['root.js', 'index.js'], false, 'assets/src/js');
        // Will make available gulp task 'scripts-build-4'
        // Will make copy of 'assets/src/js/root.js' and 'assets/src/js/index.js' in configured output folder:
        //  - 'assets/build/js/root.js'
        //  - 'assets/build/js/index.js'
        // If concatenate is disabled, crip automatically disables sourcemaps.
});
```
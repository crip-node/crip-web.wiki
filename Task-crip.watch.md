### crip.watch( name, src , deps [, base ] )

##### name
Type: `string`

Task name for gulp output. Will be prefixed with `watch-`.

##### src
Type: `string` or `array`

Glob or array of globs to read.

##### deps
Type: `string` or `array`

String or array of tasks to be executed and completed on src globs change.

##### base
Type: `string`

The place where patterns starting with / will be mounted onto `src` items.
By default is used configuration `watch.base` value (`empty string`).

```js
var gulp = require('gulp'),
    cripweb = require('cripweb');

gulp.task('task-name', function(){
    // do your default gulp stuff
});

cripweb(gulp)(function (crip) {

    crip.watch('styles', 'css/**/*', ['copy-src-clone', 'task-name'], 'assets/src');
    // Will make available gulp task 'watch-styles'
    // Will start gulp tasks 'copy-src-clone' and 'task-name' when src globs changes

    crip.config.set('copy', {base: 'assets/src', output: 'assets/copy', watch: false})
         .copy('src-clone', 'css/**/*', crip.config.get('copy.output') + '/css');
});
```
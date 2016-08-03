# Crip Node crip-web

crip-web is gulp extension to avoid boilerplate code in gulpfile.js. It allows to write short and easy undertable code compilation methods. Each method in it is configurable and fit to developer needs. 

## Crip exports tasks:
- [copy](https://github.com/crip-node/crip-web/wiki/Task-crip.copy)
- [watch](https://github.com/crip-node/crip-web/wiki/Task-crip.watch)
- [scripts](https://github.com/crip-node/crip-web/wiki/Task-crip.scripts)
- [styles](https://github.com/crip-node/crip-web/wiki/Task-crip.styles)
- [sass](https://github.com/crip-node/crip-web/wiki/Task-crip.sass)


### TODO:
 - Allows to write custom gulp tasks and register them to core same, as existing methods.
 - Add typescript compilation.
 - Watch task should not have files to watch if it runs crip defined task, it should get files from tasks.
 - Add webpack task.
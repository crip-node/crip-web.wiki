# Crip Node crip-web

crip-web is gulp extension to avoid boilerplate code in gulpfile.js. It allows to write short and easy undertable code compilation methods. Each method in it is configurable and fit to developer needs. 

## Crip exports tasks:
- [copy](https://github.com/crip-node/crip-web/wiki/Task-crip.copy)
- [watch](https://github.com/crip-node/crip-web/wiki/Task-crip.watch)
- [scripts](https://github.com/crip-node/crip-web/wiki/Task-crip.scripts)
- [webpack](https://github.com/crip-node/crip-web-webpack): execute webpack (external);

## Define your own plugin

You can easily define your own methods for cripweb. As an sample for source code take look at [cripweb-webpack](https://github.com/crip-node/crip-web-webpack/blob/master/index.js).



### TODO:
 - Add documentation for external plugin registration.
 - Fix issue with watch task heararhy
 - Concating js files char ';' should be appended to avoid joined files errors
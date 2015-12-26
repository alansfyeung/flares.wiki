# FlaresAPI Reference / sample requests
  
## Injecting
`var flaresApp = angular.module('someModule', ['flaresBase']);`
`var flaresController = flaresApp.controller('someController', ['flaresBase', ... , function(flaresAPI, ...){ ... }])`
Note: no preceding $ sign when injecting flaresAPI into controller

## Factorying
`flaresAPI('_defined-api-name_')` 
where _defined-api-name_ is [ 'member' | 'activity' | 'refData' ] 
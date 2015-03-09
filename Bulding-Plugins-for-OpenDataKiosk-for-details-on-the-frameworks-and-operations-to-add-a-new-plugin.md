The OpenDataKiosk use the yo angular generator from https://www.npmjs.com/package/generator-cg-angular to provide idioms and structures which help keep the kiosk application modular and maintainable. This framework uses grunt to serve applications up in development mode.

We've found it useful to use nvm to manage node versions. node 0.12.0 has been used to develop the framework. In order to create a new plugin, and a partial for the view, use


  nvm use v0.12.0
  yo cg-angular:partial -nameOfView, eg airMap-
  yo cg-angular:module -nameOfModule, eg AirMap-
  vi index.html


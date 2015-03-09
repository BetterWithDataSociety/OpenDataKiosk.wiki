The OpenDataKiosk use the yo angular generator from https://www.npmjs.com/package/generator-cg-angular to provide idioms and structures which help keep the kiosk application modular and maintainable. This framework uses grunt to serve applications up in development mode.

We've found it useful to use nvm to manage node versions. node 0.12.0 has been used to develop the framework. In order to create a new plugin, and a partial for the view, use


    nvm use v0.12.0
    yo cg-angular:partial -nameOfView, eg airMap-
    yo cg-angular:module -nameOfModule, eg AirMap-
    vi index.html


In order to make your plugin visible to the framework, you will need to add a.dependency and a run method to your modules main .js file. As an example, see OpenDataKiosk/AirMap/AirMap.js. here are the relevant entries:

    angular.module('AirMap', ['ui.bootstrap','ui.utils','ngRoute','ngAnimate','OpenDataKiosk']);

This adds the OpenDataKiosk dependency so that the module can use the kiosks service registry.

    angular.module('AirMap').run(function(ActivePluginRegisterService) {
        ActivePluginRegisterService.registerPlugin('environment','airMap', {});
    });

This registers an AirMap plugin under the environment category with the name airMap. the third parameter is a configuration map passed through the framework to your controller.


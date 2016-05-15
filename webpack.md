You need to disable the require in the v-grid.html
````code
<!-- <require from="./v-grid.css"></require> -->
````
, and import css in the VM.
````code
//v-grid.js
import './v-grid.css';
````
in the v-grid.css
change to below:
````code
@font-face {
  font-family: "Glyphicons Halflings";
  src: url("./glyphicons-halflings-regular-fromBootstrap.woff2");
}
````
example main.js with the plugin reference

````code
var Promise = require('bluebird'); // Promise polyfill for IE11
import {bootstrap} from 'aurelia-bootstrapper-webpack';

import '../node_modules/bootstrap/dist/css/bootstrap.css';
import '../node_modules/font-awesome/css/font-awesome.css';

import '../styles/styles.css';

bootstrap(function(aurelia) {
  aurelia.use
    .standardConfiguration()
    .developmentLogging()
    .plugin("vGrid/plugin");

  aurelia.start().then(() => aurelia.setRoot('app', document.body));
});
````
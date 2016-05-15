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
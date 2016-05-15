You need to disable the require in the v-grid.html

<!-- <require from="./v-grid.css"></require> -->

, and import css in the VM.
//v-grid.js
import './v-grid.css';

in the v-grid.css
change to below:
@font-face {
  font-family: "Glyphicons Halflings";
  src: url("./glyphicons-halflings-regular-fromBootstrap.woff2");
}
UI Framework: Vue.js

Run: 

1. cd ui
2. npm install
3. (Temp)work around a build problem:

Cannot find ~dropzone/dist/dropzone.css when Vue is Runtime-only

https://github.com/rowanwins/vue-dropzone/issues/185

Manually go to ui/node_modules/vue2-dropzone/dist/vue2Dropzone.css remove the `~` in the first line

4. npm run start

Build:

Due to element UI defect, to build bundle locally, switch the Uglifyjs plugin of webpack 3 to use version >1.0 (by default it's version 0.4.6)

cd to "steemitgame-website/ui/node_modules/webpack/node_modules" and run "npm install uglifyjs-webpack-plugin@1.1.8"
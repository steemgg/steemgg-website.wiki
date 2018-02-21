UI Framework: Vue.js

Run: 

1. cd ui
2. npm install
3. (Temp)work around a build problem:

Cannot find ~dropzone/dist/dropzone.css when Vue is Runtime-only

https://github.com/rowanwins/vue-dropzone/issues/185

Manually go to ui/node_modules/vue2-dropzone/dist/vue2Dropzone.css remove the `~` in the first line

4. npm run start
UI Framework: Vue.js

Run: 

1. cd ui
2. npm install
3. npm run start

To Build:

Due to element UI defect, to build bundle locally, switch the Uglifyjs plugin of webpack 3 to use version >1.0 (by default it's version 0.4.6)

cd to "steemitgame-website/ui/node_modules/webpack/node_modules" and run "npm install uglifyjs-webpack-plugin@1.1.8"
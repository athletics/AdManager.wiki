Welcome to the ad-manager wiki!

## General Notes
* Requires:
  * jQuery - make sure this is loaded before admanager.js
  * Google Publisher Tag (GPT) library - dynamically loaded by [manager.js](../../blob/master/src/modules/manager.js)

### JavaScript
* Ad Manager modules are written in the JavaScript Module Pattern under the global namespace `admanager`.
* A console logger can be enabled globally in [util.js](../../blob/master/src/modules/util.js) by setting `_debug_enable = true`. This provides a local `debug()` method in each JS module for convenience.
* See code convention notes in [Contributing Guidelines](../Contributing-Guidelines)

### Grunt
This project comes with a [Grunt config](../../blob/master/gruntfile.js) for concatenation and minification.
* Recommended plugins:
  * *grunt-contrib-uglify*
  * *grunt-contrib-watch*

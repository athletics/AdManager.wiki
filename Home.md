Welcome to the ad-manager wiki!

## General Notes

### Grunt
* Recommended plugins:
  * *grunt-contrib-uglify*
  * *grunt-contrib-watch*

### JavaScript
* Dependencies:
  * jQuery
  * GPT JavaScript library (dynamically loaded by [manager.js](../../blob/master/src/modules/manager.js))
* Ad Manager modules are written in the JavaScript Module Pattern under the global namespace `admanager`.
* A console logger can be enabled globally in [util.js](../../blob/master/src/modules/util.js) by setting `_debug_enable = true`. This provides a local `debug()` method in each JS module for convenience.
* See code convention notes in [Contributing Guidelines](../Contributing-Guidelines)
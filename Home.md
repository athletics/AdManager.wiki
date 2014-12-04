## Start Here

1. See the [Basic Usage](../wiki/Basic-Usage) examples.
2. See the [General Notes](#general-notes) below.
3. For more details, see these reference pages:
   1. [Config Object](../wiki/Config-Object)
   2. [Inventory Object](../wiki/Inventory-Object)
   3. [Events](../wiki/Events)
4. Contributing - [Contributing Guidelines](../wiki/Contributing-Guidelines)

## General Notes
* Required libraries:
  * **jQuery** - Make sure you load this before admanager.js
  * **Google Publisher Tag (GPT) library** - This is automatically loaded by [manager.js](../blob/master/src/modules/manager.js).
* Ad Manager modules are written in the JavaScript Module Pattern under the global namespace `admanager` (`window.admanager`).
* A console logger can be enabled globally in [util.js](../blob/master/src/modules/util.js) by setting `_debug_enable = true`. This provides a local `debug()` method in each JS module for convenience.


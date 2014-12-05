## Start Here

1. See the [Basic Usage](../wiki/Basic-Usage) example. And optionally, [Dynamic Insertion](../wiki/Dynamic-Insertion).
2. Read [General Notes](#general-notes) below.
3. Read [Configuration Notes](../wiki/Configuration-Notes)
3. Reference pages:
   1. [Config Object](../wiki/Config-Object)
   2. [Inventory Object](../wiki/Inventory-Object)
   3. [Events](../wiki/Events)
4. [Contributing Guidelines](../wiki/Contributing-Guidelines)

## General Notes
1. Required libraries:
  * **jQuery** - Make sure you load this before admanager.js
  * **Google Publisher Tag (GPT) library** - This is automatically loaded by [manager.js](../blob/master/src/modules/manager.js).

2. Ad Manager modules are written in the JavaScript Module Pattern under the global namespace `admanager` (`window.admanager`).

3. A console logger can be enabled globally in [util.js](../blob/master/src/modules/util.js) by setting `_debug_enable = true`. This provides a local `debug()` method in each JS module for convenience.


## Initial Config and Augmentation

1. An initial config is passed into the Ad Manager at load time via `window.admanager.bootstrap.init(config)` (see [Basic Usage](../wiki/Basic-Usage) example). It's possible to augment this initial config by importing JSON via a DOM data-attribute. The Ad Manager uses two parameters in the initial config to determine where to import from. 

   For ex., in an SPA application, if you wish to load ads only on initial load and suppress further ad loading on subsequent page loads, it's possible to pass config JSON via DOM element that disables the Ad Manager.

   Example:
   ```javascript
   <div class="ad_page_config" data-page-config=""></div>
   <script>
   
   </script>
   ```
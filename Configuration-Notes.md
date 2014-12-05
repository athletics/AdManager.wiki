## Initial Config, Config Augmentation

1. An initial config is passed into the Ad Manager at load time via `window.admanager.bootstrap.init(config)` (see [Basic Usage](../wiki/Basic-Usage) example). 

   In addition, It's possible to augment this initial config by importing JSON via a DOM element data attribute. The Ad Manager uses the parameter `page_config_attr` in the initial config to determine where to import from. 

   For ex., in an SPA application, if you wish to load ads only on initial load and suppress further ad loading on subsequent page loads, it's possible to pass config JSON via DOM element that disables the Ad Manager.

   Example:
   ```javascript
   <div data-ad-page-config='{"enabled":true,"targeting":[]}'></div>
   <script>
   var config = {
       account: 1234567,
       client_type: 'desktop',
       page_config_attr: 'ad-page-config',
       inventory: [
           {
               slot: 'Unit_Name_in_DFP',
               id: 'data_attribute_id',
               iteration: 0,
               sizes: [
                   [728, 90],
                   [970, 250],
                  [1000, 220] 
               ],
               type: 'desktop',
               dynamic: false
           }
       ]
   };
   window.AdManager(config);
   </script>
   ```
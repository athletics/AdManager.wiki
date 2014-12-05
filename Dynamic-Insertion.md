## Overview

**Note:** This feature is optional. Read [Basic Usage](../wiki/Basic-Usage) before continuing.

This feature allows Ad Manager to dynamically insert a variable number of new ad positions on the fly, without predetermined ad containers. The insertion.js submodule contains logic that analyzes the DOM nodes in a specified text area to determine the optimal places where to insert ads.

## Instructions

1. Add new inventory items that reflect the maximum possible number of dynamically inserted ads. Note that each inventory item should have unique and `slot` and `id` values.

   ```javascript
   <script>
   var config = {
       ...
       inventory: [
           {
               slot: 'Unit_Name_in_DFP_1',
               id: 'ad_id_1',
               iteration: 0,
               sizes: [
                   [300, 250],
                   [300, 425],
                   [300, 600]
               ],
               type: 'desktop',
               dynamic: true,
               local_context: '.article-body'
           },
           {
               slot: 'Unit_Name_in_DFP_2',
               id: 'ad_id_2',
               iteration: 0,
               sizes: [
                   [300, 250],
                   [300, 425],
                   [300, 600]
               ],
               type: 'desktop',
               dynamic: true,
               local_context: '.article-body'
           },
           {
               slot: 'Unit_Name_in_DFP_3',
               id: 'ad_id_3',
               iteration: 0,
               sizes: [
                   [300, 250],
                   [300, 425],
                   [300, 600]
               ],
               type: 'desktop',
               dynamic: true,
               local_context: '.article-body'
           }
       ]
   };
   window.admanager.bootstrap.init(config);
   </script>
   ```
2. Set the additional options `dynamic: true` and `local_context` in the Ad Manager config.

3. In addition to the `local_context`, an insertion class `app_ad_insert_after` must also be added to a DOM node in the context to indicate specifically where the second ad should be inserted.

   ```javascript
   <body>
       <div class="article-body">
           <p>Paragraph 1</p>
           <p class="app_ad_insert_after">Paragraph 2</p>
           <p>Paragraph 3</p>
       </div>
       <script>
       var config = {
           ...
           inventory: [
               {
                   ...
                   dynamic: true,
                   local_context: '.article-body'
               }
           ]
       };
       window.admanager.bootstrap.init(config);
       </script>
   </body>
   </html>
   ```

4. If a more specific outer/main context is needed (the default context is `<body>`), the property `context` can be added to the config. This is needed when keeping multiple contexts or articles separate, such as in infinite scroll applications. In the example below, it is `.article`.

   ```javascript
   <body>
       <div class="article">
           <div class="article-body">
               <p>Paragraph 1</p>
               <p class="app_ad_insert_after">Paragraph 2</p>
               <p>Paragraph 3</p>
           </div>
       </div>
       <script>
       var config = {
           ...
           context: '.article',
           inventory: [
               {
                   ...
                   dynamic: true,
                   local_context: '.article-body'
                   }
               ]
           };
       };
       window.admanager.bootstrap.init(config);
       </script>
   </body>
   </html>
   ```

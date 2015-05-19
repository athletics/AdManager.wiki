A config object is required to initialize the Ad Manager.

| Property Name           | Type    |           |
| ----------------------- | ------- | --------- |
| `account`               | Integer |           |
| `clientType`            | String  |           |
| `pageConfigAttr`        | String  | Optional  |
| `inventory`             | Array   |           |
| `context`               | String  | Optional  |
| `enabled`               | Boolean |           |
| `insertExclusion`       | Array   | Optional  |
| `targeting`             | Array   |           |

Example:
```javascript
var config = {
    account: 1234567,
    clientType: 'desktop',
    pageConfigAttr: 'ad-page-config',
    inventory: [
        {
            slot: 'Unit_Name_in_DFP',
            id: 'data_attribute_id',
            iteration: 0,
            sizes: [
                [ 728, 90 ],
                [ 970, 250 ],
                [ 1000, 220 ] 
            ],
            type: 'desktop',
            dynamic: false
        }
    ]
};
AdManager( config );
```

  ---

* #### account

  **Type:** Integer

  **Default:** `none; must be specified`

  **Description:** Your network code. You can find your network code in the "Admin" tab of DFP.

  ---

* #### clientType

  **Type:** String

  **Default:** `none; must be specified`

  **Description:** This declares the client type (desktop, tablet, mobile). The value should be set by an external client-detection script and will be used to compare against each inventory item to see whether the item should be displayed or not for that client.

  For example, if a desktop device is detected, this value should be set to `client_type: 'desktop'` and items in the inventory array that match (`type: 'desktop'`) will be displayed. This allows you to include both desktop and mobile inventory items, but only shown the appropriate ones according to what `client_type` is set to at load time.

  ---

* #### pageConfigAttr

  **Type:** String

  **Default:** `'ad-page-config'`

  **Description:** Optional DOM element data attribute name that Ad Manager uses to import additional config parameters (JSON) from. By default, Ad Manager will look for JSON in an attribute named `data-ad-page-config`.

  See [Configuration Notes](../wiki/Configuration-Notes) for more details.

  ---

* #### inventory

  **Type:** Array

  **Default:** `none; must be specified`

  **Description:** An array of one or more objects that define different ad types. See the Inventory section below.

  Example:
  ```javascript
  var config = {
      ...
      inventory: [
          {
              slot: 'Unit_Name_1',
              id: 'ad_id_1',
              iteration: 0,
              sizes: [
                  [ 728, 90 ],
                  [ 970, 250 ],
                  [ 1000, 220 ] 
              ],
              type: 'desktop',
              dynamic: false
          },
          {
              slot: 'Unit_Name_2',
              id: 'ad_id_2',
              iteration: 0,
              sizes: [
                  [ 728, 90 ],
                  [ 970, 250 ],
                  [ 1000, 220 ] 
              ],
              type: 'desktop',
              dynamic: false
          },
          {
              slot: 'Unit_Name_3',
              id: 'ad_id_3',
              iteration: 0,
              sizes: [
                  [ 728, 90 ],
                  [ 970, 250 ],
                  [ 1000, 220 ]
              ],
              type: 'desktop',
              dynamic: false
          }
      ]
  };
  ```

  ---

* #### context

  **Type:** String

  **Default:** `'body'; optional`

  **Description:** The is used as a jQuery selector that specifies the DOM context where ads are to be inserted. In standard cases this will be static since there will only be one page. In infinite scroll applications, there may exist multiple pages in a single window and this provides a way to distinguish one page/context from another.

  ---

* #### enabled
  
  **Type:** Boolean

  **Default:** `true; optional`

  **Description:** This provides a way to disable the Ad Manager.

  ---

* #### insertExclusion
  
  **Type:** Array

  **Default:** `(see below); optional`

  **Description:** When using the dynamic insertion feature, this allows customization of what body elements to exclude when looking for valid insertion points.

  If not provided, the default array contains:
  * 'img'
  * 'iframe'
  * 'video'
  * 'audio'
  * '.video'
  * '.audio'
  * '.app_ad_unit'

  Example:
  ```javascript
  var config = {
      ...
      insertExclusion: [
          'img',
          'iframe',
          'video',
          'audio',
          '.video',
          '.audio',
          '.app_ad_unit'
      ]
  };
  ```
 
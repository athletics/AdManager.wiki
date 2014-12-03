#### Contents
* [Config Object](#config-object)
* [Inventory Object](#inventory-object)

---

### Config Object

A config object is required to initialize the Ad Manager.

| Property Name      | Type    |           |
| ------------------ | ------- | --------  |
| `account`          | Integer |           |
| `client_type`      | String  |           |
| `inventory`        | Array   |           |
| `context`          | String  | Optional  |

Example:
```javascript
var config = {
    account: 2322946,
    client_type: 'desktop',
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
```

  ---

* #### account

  **Type:** Integer

  **Default:** `none; must be specified`

  **Description:** Your network code. You can find your network code in the "Admin" tab of DFP.

  ---

* #### client_type

  **Type:** String

  **Default:** `none; must be specified`

  **Description:** This declares the client type (desktop, tablet, mobile). The value should be set by an external client-detection script and will be used to compare against each inventory item to see whether the item should be displayed or not for that client.

  For example, if a desktop device is detected, this value should be set to `client_type: 'desktop'` and items in the inventory array that match (`type: 'desktop'`) will be displayed. This allows you to include both desktop and mobile inventory items, but only shown the appropriate ones according to what `client_type` is set to at load time.

  ---

* #### inventory

  **Type:** Array

  **Default:** `none; must be specified`

  **Description:** An array of one or more objects that define different ad types. See the Inventory section below.

  Example:
  ```javascript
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
  ```

  ---

* #### context

  **Type:** String

  **Default:** `'body'; optional`

  **Description:** The is used as a jQuery selector that specifies the DOM context where ads are to be inserted. In standard cases this will be static since there will only be one page. In infinite scroll applications, this will need to be dynamic and determined each time the user loads a new page.

***

### Inventory Object

The inventory array is a collection of objects that represent different ad positions.

| Property Name      | Type    |                                     |
| ------------------ | ------- | ----------------------------------- |
| `slot`             | String  |                                     |
| `id`               | String  |                                     |
| `iteration`        | Integer | Optional                            |                  
| `sizes`            | Array   |                                     |
| `dynamic`          | Boolean |                                     |
| `local_context`    | String  | Optional (required if dynamic:true) |

Example:
```javascript
var config = {
    account: 1234567,
    type: 'desktop',
    inventory: [
        {
            slot: 'div-gpt-ad-123456789-1',
            id: 'leaderboard_ad',
            sizes: [
                [728, 90],
                [970, 250],
                [1000, 220] 
            ],
            type: 'desktop',
            dynamic: false
        },
        {
            slot: 'div-gpt-ad-123456789-2',
            id: 'footer_ad',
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
```

---

* #### type

  **Type:** String

  **Default:** `none; must be specified`

  **Description:** This determines if the ad will appear on desktop or mobile devices. By default, ads will appear on desktop devices only. The device type is natively detected by AdManager using...

  Possible values:
  * `"desktop"`
  * `"mobile"`

  ---

* #### dynamic

  **Type:** Boolean

  **Default:** `false`

  **Description:** This enables/disables dynamic insertion. If set to `false`, AdManager will expect a `<div>` container on the page with an `id` attribute that corresponds to the id declared in the Inventory object.

  ---

* #### local_context

  **Type:** String

  **Default:** `none; optional`

  **Description:** This is needed only for dynamic insertion. The string is a jQuery selector that specifies an nth-child insertion point for the new ad.

  Example:
  ```javascript
  var config = {
      account: 2322946,
      type: 'desktop',
      inventory: [
          {
              slot: 'div-gpt-ad-123456789-1',
              id: 'main_col_ad',
              iteration: 0,
              sizes: [
                  [728, 90],
                  [970, 250],
                  [1000, 220] 
              ],
              type: 'desktop',
              dynamic: true,
              local_context: '.main-col'
          }
      ]
  };
  ```

***
## Inventory Object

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


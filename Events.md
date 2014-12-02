### Events

Custom jQuery events handled under the namespace `GPT`.

| Event Type           | Parameters      | Trigger Source  |
| -------------------- | --------------- | --------------- |
| `GPT:initPageAds`    |                 | internal        |
| `GPT:libraryLoaded`  |                 | internal        | 
| `GPT:adUnitRendered` | `name, size`    | internal        |
| `GPT:slotsDefined`   |                 | internal        |
| `GPT:scroll`         |                 | external        |
| `GPT:resize`         |                 | external        |
| `GPT:updateUI`       |                 | external        |

Example:
```javascript
$(document).on('GPT:slotsDefined', function() {
   _display_page_ads();
});

$.event.trigger( 'GPT:slotsDefined' );
```

***

* #### GPT:initPageAds

  This is triggered once when ads are initialized.

  ---

* #### GPT:libraryLoaded

  This is triggered once when the GPT library is loaded.

  ---

* #### GPT:adUnitRendered

  This is triggered each time an ad is rendered. Bind to this event to receive notification of a particular ad that has rendered.

  | Parameter       | Type   | Description             |
  | --------------- | ------ | ----------------------- |
  | name            | String | The name of the ad unit |
  | size            | String | The size of the ad unit |

  Example:
  ```javascript
  $(document).on('GPT:adUnitRendered', function (options) {
     console.log(options.name);
     console.log(options.size);
  });
  ```
  ---

* #### GPT:slotsDefined

  This is triggered when slots are successfully defined, but before ads are rendered.
  
  ---

* #### GPT:scroll

  This is a white-label event not triggered by the Ad Manager. Trigger this from a global window scroll handler.

  ---

* #### GPT:resize 
 
  This is a white-label event not triggered by the Ad Manager. Trigger this from a global window resize handler.

  ---

* #### GPT:updateUI

  This is a white-label event not triggered by the Ad Manager. Trigger this from any external handler.

***
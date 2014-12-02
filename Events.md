### Events

Events are handled through jQuery events under the namespace `GPT`.

| Event Type           | Parameters           |
| -------------------- | -------------------- |
| `GPT:initPageAds`    |                      |
| `GPT:libraryLoaded`  |                      |
| `GPT:adUnitRendered` | `name, size`         |
| `GPT:slotsDefined`   |                      |
| `GPT:scroll`         |                      |
| `GPT:resize`         |                      |
| `GPT:updateUI`       |                      |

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
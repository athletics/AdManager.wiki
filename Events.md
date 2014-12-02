### Events

Events are handled through jQuery events under the namespace `GPT`.

| Event                | Arguments            |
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

  Triggered once when ads are initialized.

  ---

* #### GPT:libraryLoaded

  Triggered once when the GPT library is loaded.

  ---

* #### GPT:adUnitRendered

  Triggered each time an ad is rendered.

  ---

* #### GPT:slotsDefined

  Triggered when slots are successfully defined, but before ads are rendered.
  
  ---

* #### GPT:scroll

  This is a white-label event not triggered by the Ad Manager. Trigger this from a global window scroll handler.

  ---

* #### GPT:resize 
 
  This is a white-label event not triggered by the Ad Manager. Trigger this from a global window resize handler.

  ---

* #### GPT:updateUI

  This is a white-label event not triggered by the Ad Manager. Trigger this from an external handler to update the ads.

***
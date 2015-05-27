## Standard

1. Require *AdManager.js* or use one of the pre-compiled versions already in [dist](../tree/master/dist).
2. Load and initialize the module and pass the appropriate configuration parameters.

    ```javascript
    <!doctype html>
    <html>
    <head>
        <meta charset="utf-8">
        <title>Ad Manager Example</title>
    </head>
    <body>
        <div class="app_ad_unit" data-id="My_ID" data-client-type="desktop">
        <script src="lib/jquery.js"></script>
        <script src="js/AdManager.js"></script>
        <script>
        var config = {
            account: 1234567,
            clientType: 'desktop', // Set this dynamically
            inventory: [
                {
                    slot: 'Unit_Name_in_DFP',
                    id: 'My_ID',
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
        </script>
    </body>
    </html>
    ```

## Dynamic Insertion (optional)

See [Dynamic Insertion](../wiki/Dynamic-Insertion).

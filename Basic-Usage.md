## Standard

1. Compile *admanager.js* or use one of the pre-compiled versions already in [/dist](../tree/master/dist).
2. Load and initialize the module and pass the appropriate configuration parameters. Be sure to include jQuery.

    ```javascript
    <!doctype html>
    <html>
    <head>
        <meta charset="utf-8">
        <title>Ad Manager Example</title>
        <script src="path_to_lib/jquery.js"></script>
        <script src="js/admanager.js"></script>
    </head>
    <body>
        <div class="app_ad_unit" data-id="My_ID" data-client-type="desktop">
        <script>
        var config = {
            account: 1234567,
            client_type: 'desktop', // Set this dynamically
            inventory: [
                {
                    slot: 'Unit_Name_in_DFP',
                    id: 'My_ID',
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
        window.admanager.bootstrap.init(config);
        </script>
    </body>
    </html>
    ```

## Dynamic Insertion (optional)

See [Dynamic Insertion](../wiki/Dynamic-Insertion).

1. Compile and/or minify the module or use one of the versions already in /dist.
2. Load and initialize the module and pass the appropriate configuration parameters.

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
        <div class="app_ad_unit" data-id="data_attribute_id">
        <script>
        var config = {
            account: 2322946,
            type: 'desktop',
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
        window.admanager.bootstrap.init(config);
        </script>
    </body>
    </html>
    ```

3. The example above assumes a predetermined container with the data-attribute `data_attribute_id` that matches an inventory item. Note that Ad Manager can also dynamically inject ads using the "insertion" feature. To do this, simply pass the additional options below.

   Note that in addition to the `insertion_context`, an insertion class `app_ad_insert_after` must also be added to a DOM node within to indicate where the ad should be inserted after.

    ```javascript
    <body>
        <div class="box">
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
                    insertion_context: '.box'
                }
            ]
        };
        window.admanager.bootstrap.init(config);
        </script>
    </body>
    </html>
    ```

4. If a more specific context is needed (the default context is `<body>`), the property `context_selector` can be added to the config. This is needed when keeping multiple contexts or segments separate in infinite scroll applications.

    ```javascript
    <body>
        <div class="segment">
            <div class="box">
                <p>Paragraph 1</p>
                <p class="app_ad_insert_after">Paragraph 2</p>
                <p>Paragraph 3</p>
            </div>
        </div>
        <script>
        var config = {
            ...
            context_selector: '.segment'
        };
        window.admanager.bootstrap.init(config);
        </script>
    </body>
    </html>
    ```

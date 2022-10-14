### [[Previous Step|Step 3]]

# Load the Configuration

We will split the logic into two parts. Loading of the configuration file and rendering of the banner.

## Code Overview

The class will contain a method to load the configuration file from cache first, otherwise make a request to load the file.

### Input Parameters

The load method will require two inputs:

  * Web Url
  * File Url

These properties will be passed in through the extension's properties. We will store the configuration in cache to ensure we do not make unnecessary calls everytime the page reloads.

```ts
// See if the cache has the information
let cacheData = sessionStorage.getItem(strings.CACHE_KEY);
if (cacheData) {
    try {
        // Log
        Log.info(strings.LOG_KEY, "Loading data from cache...");

        // Try to convert the data
        this._config = JSON.parse(cacheData);

        // Log
        Log.info(strings.LOG_KEY, "Configuration was set from cache...");

        // Resolve the request
        resolve(null);
        return;
    }
    catch (ex) { this._config = {}; }
}
```

### Load the Configuration File

If the cache doesn't contain the configuration, then we will load the file and convert the contents of it. This data will be stored in the session storage. We will use the built-in logging, which is very useful for troubleshooting issues. We will demonstrate this later on when we are testing it.

```ts
// Load the web
Web(webUrl).getFileByUrl(fileUrl).content().execute(
    // Success
    content => {
        // Convert the string to a json object
        try {
            // Log
            Log.info(strings.LOG_KEY, "Configuration file read. Converting it to a JSON object.");

            // Convert the file content to a string
            let cfgContent = String.fromCharCode.apply(null, new Uint8Array(content));
            this._config = JSON.parse(cfgContent);

            // Log
            Log.info(strings.LOG_KEY, "Saving the configuration file to cache.");

            // Save the content to cache
            sessionStorage.setItem(strings.CACHE_KEY, cfgContent);

            // Log
            Log.info(strings.LOG_KEY, "Configuration file stored in cache successfully.");
        }
        catch (ex) { this._config = {}; }

        // Resolve the request
        resolve(null);
    },

    // Error
    err => {
        // Default the configuration
        this._config = {};

        // Log
        Log.info(strings.LOG_KEY, "Configuration file not found.");

        // Log
        Log.info(strings.LOG_KEY, "Updating the cache to store nothing.");

        // Set the session storage
        sessionStorage.setItem(strings.CACHE_KEY, JSON.stringify({}));

        // Log
        Log.info(strings.LOG_KEY, "Configuration file stored in cache successfully.");

        // File may not exist
        resolve(null);
    }
);
```

### banner-config.ts (./src/extensions/globalBanner/banner-config.ts)

Copy the contents of the code below and create the `banner-config.ts` file.

```ts
import { Log } from '@microsoft/sp-core-library';
import { Web } from "gd-sprest";
import * as strings from 'GlobalBannerApplicationCustomizerStrings';

// Site Configuration
export interface ISiteConfiguration {
    color?: string;
    html?: string;
}

/**
 * Configuration
 */
export class Configuration {
    private static _config: { [key: string]: ISiteConfiguration } = null;
    public static get Sites(): { [key: string]: ISiteConfiguration } { return this._config; }

    // Loads the configuration file
    public static load(webUrl: string, fileUrl: string) {
        // Return a promise
        return new Promise((resolve) => {
            // See if the cache has the information
            let cacheData = sessionStorage.getItem(strings.CACHE_KEY);
            if (cacheData) {
                try {
                    // Log
                    Log.info(strings.LOG_KEY, "Loading data from cache...");

                    // Try to convert the data
                    this._config = JSON.parse(cacheData);

                    // Log
                    Log.info(strings.LOG_KEY, "Configuration was set from cache...");

                    // Resolve the request
                    resolve(null);
                    return;
                }
                catch (ex) { this._config = {}; }
            }

            // Log
            Log.info(strings.LOG_KEY, `Loading the configuration file from ${webUrl}/${fileUrl}.`);

            // Load the web
            Web(webUrl).getFileByUrl(fileUrl).content().execute(
                // Success
                content => {
                    // Convert the string to a json object
                    try {
                        // Log
                        Log.info(strings.LOG_KEY, "Configuration file read. Converting it to a JSON object.");

                        // Convert the file content to a string
                        let cfgContent = String.fromCharCode.apply(null, new Uint8Array(content));
                        this._config = JSON.parse(cfgContent);

                        // Log
                        Log.info(strings.LOG_KEY, "Saving the configuration file to cache.");

                        // Save the content to cache
                        sessionStorage.setItem(strings.CACHE_KEY, cfgContent);

                        // Log
                        Log.info(strings.LOG_KEY, "Configuration file stored in cache successfully.");
                    }
                    catch (ex) { this._config = {}; }

                    // Resolve the request
                    resolve(null);
                },

                // Error
                err => {
                    // Default the configuration
                    this._config = {};

                    // Log
                    Log.info(strings.LOG_KEY, "Configuration file not found.");

                    // Log
                    Log.info(strings.LOG_KEY, "Updating the cache to store nothing.");

                    // Set the session storage
                    sessionStorage.setItem(strings.CACHE_KEY, JSON.stringify({}));

                    // Log
                    Log.info(strings.LOG_KEY, "Configuration file stored in cache successfully.");

                    // File may not exist
                    resolve(null);
                }
            );
        });
    }
}
```

### [[Next Step|Step 5]]
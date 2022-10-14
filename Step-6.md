### [[Previous Step|Step 5]]

# Test the Banner

This section will go over testing the solution before packaging it. The first thing we need to do is upload the configuration file to a specified location. For this code example, we will store the file here: `/sites/dev/siteassets/banner.json`

## Set Custom Properties

The `./config/serve.json` properties will need to be updated to test the solution. Update the `pageUrl` to reflect the SPO/SP2019 page to test the extension against. Set the `properties` to reflect the location of the configuration file.

```json
{
  "default": {
    "pageUrl": "https://[tenant].sharepoint.com/sites/dev/SitePages/Home.aspx",
    "customActions": {
      "3aac44bc-f81b-4650-966e-841358885d9c": {
        "location": "ClientSideExtension.ApplicationCustomizer",
        "properties": {
          "webUrl": "/sites/dev",
          "fileUrl": "siteassets/banner.json"
        }
      }
    }
  }
}
```

## Test the Solution

### Serve the Solution

Run `gulp serve` to start testing the solution. It will automatically open the test page defined. Once opened, click on `Load debug scripts` to view the page.

![Load Debug Scripts](https://github.com/gunjandatta/spfx-banner/wiki/images/load-debug-scripts.png)

_Note - If you get an error stating the manifest couldn't be loaded, refresh the page after ensuring the solution has been compiled and is ready to serve the test page._

### View Dev Site

The configuration file has an entry for our /sites/dev site, so it should display the custom banner, as shown below.

![Dev Site Test](https://github.com/gunjandatta/spfx-banner/wiki/images/test-banner-1.png)

### View Other Site

Now update the url and remove "/sites/dev" to test against another site. This should display the default banner, since no configuration is set for it.

![Home Site Test](https://github.com/gunjandatta/spfx-banner/wiki/images/test-banner-2.png)

_Note - You will need to keep the querystring information, in order to test the banner solution._

### Developer Dashboard

On either page, if you press `Ctrl+F12` it will open the `Developer Dashboard`. This is an extremely useful tool for troubleshooting issues.

![Developer Dashboard](https://github.com/gunjandatta/spfx-banner/wiki/images/developer-dashboard.png)

### [[Next Step|Step 7]]
### [[Previous Step|Step 7]]

# Package & Deploy to SharePoint

Run `npm run package` to clean, build, bundle and package the solution.

_Note - For a SP2019 environment, you may have to run the commands separately. I've added the package build to minimize this into a single command. If you are experiencing errors, try to run them individually._

## Lint Issues

Depending on the version of SPFx currently run, the build may fail. This is due to updates to the lint configuration. Ideally you should go back and fix the code, but sometimes it's valid.

### Update ESLint Configuration (./.eslintrc.js)

We will add rules to ignore. Again, you should review and figure out which to ignore. This is just a simple walkthrough for a creating a dynamic banner.

```js
require('@rushstack/eslint-config/patch/modern-module-resolution');
module.exports = {
  extends: ['@microsoft/eslint-config-spfx/lib/profiles/default'],
  parserOptions: { tsconfigRootDir: __dirname },
  rules: {
    "prefer-const": "off",
    "@typescript-eslint/explicit-function-return-type": "off",
    "@typescript-eslint/naming-convention": "off",
    "@typescript-eslint/no-floating-promises": "off",
    "@typescript-eslint/no-unused-vars": "off",
    "@typescript-eslint/no-explicit-any": "off",
    "@typescript-eslint/typedef": "off",
  }
};
```

## Upload to App Catalog

The solution file (./sharepoint/solution/spfx-banner.sppkg) can now be uploaded to the app catalog.

![Add to App Catalog](https://github.com/gunjandatta/spfx-banner/wiki/images/add-to-app-catalog.png)

## Deploy the Solution

Ensure the `make this solution available to all sites in the organization` is selected for SharePoint Online environments. This is not necessary for SharePoint 2019 environments. Click on `Deploy` to deploy the SPFx solution.

![Deploy Solution](https://github.com/gunjandatta/spfx-banner/wiki/images//deploy-solution.png)

Once deployed, validate that no errors exist. This can happen if the custom properties are not formatted correctly.

![Validate Package](https://github.com/gunjandatta/spfx-banner/wiki/images//validate-package.png)

### Test Solution

Access a site that isn't defined in the configuration and validate the default banner.

![Demo 1](https://github.com/gunjandatta/spfx-banner/wiki/images/demo-1.png)

Access a site that is defined in the configuration and validate the default banner.

![Demo 2](https://github.com/gunjandatta/spfx-banner/wiki/images/demo-2.png)

## View Tenant Wide Extensions (SharePoint Online Only)

From the app catalog site, access the site contents and select the `Tenant Wide Extensions` list. You can edit the configuration and modify the custom properties.

![Tenant Wide Extensions](https://github.com/gunjandatta/spfx-banner/wiki/images/tenant-wide-extensions.png)

### [[Next Step|Step 9]]
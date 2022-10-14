### [[Previous Step|Step 6]]

# Deployment Options

Currently, SharePoint Online has the abililty to enable SPFx solution across the tenant. SharePoint 2019 is limited to `WebParts` only. This is a problem for SharePoint 2019 On-Premise environments. Refer to [this link](https://github.com/SharePoint/sp-dev-docs/issues/3590) for additional details on this limitation.

## SharePoint Online

The `skipFeatureDeployment` feature deployment is required to deploy this solution against all sites in the tenant. This option can be found in the `./config/package-solution.json` file.

The `./sharepoint/ClientSideInstance.xml` file is used for SharePoint Online. This file must be modified to include the location of the custom configuration file. These properties were set in the `./config/serve.json` file in the previous step. For deployment to `Test` or `Production`, you can set these values in this file.

### ClientSideInstance (./sharepoint/ClientSideInstance.xml)

This generated file is the associated Web Feature that is deployed with the SPFx solution. The properties will need to be updated with the format being JSON stringified.

```xml
<?xml version="1.0" encoding="utf-8"?>
<Elements xmlns="http://schemas.microsoft.com/sharepoint/">
    <ClientSideComponentInstance
        Title="GlobalBanner"
        Location="ClientSideExtension.ApplicationCustomizer"
        ComponentId="3aac44bc-f81b-4650-966e-841358885d9c"
        Properties="{&quot;webUrl&quot;:&quot;/sites/dev&quot;,&quot;fileUrl&quot;:&quot;siteassets/banner.json&quot;}">
    </ClientSideComponentInstance>
</Elements>
```

## SharePoint 2019

The `skipFeatureDeployment` feature is also required to be set. When we deploy this solution globally, it will make the SPFx App available on all sites but will not activate the Web feature associated with the solution. We will create the additional WSP solution for global deployments in SP2019 On-Premise environments in [[Step 9|Step 9]] to complete this part. Similar to SPO, we will update the properties to reflect the location of the configuration file.

### Elements (./sharepoint/elements.xml)

```xml
<?xml version="1.0" encoding="utf-8"?>
<Elements xmlns="http://schemas.microsoft.com/sharepoint/">
    <CustomAction
        Title="GlobalBanner"
        Location="ClientSideExtension.ApplicationCustomizer"
        ClientSideComponentId="3aac44bc-f81b-4650-966e-841358885d9c"
        ClientSideComponentProperties="{&quot;webUrl&quot;:&quot;/sites/dev&quot;,&quot;fileUrl&quot;:&quot;siteassets/banner.json&quot;}">
    </CustomAction>
</Elements>
```

## Configuration Updates

For SharePoint Online, a `Tenant Wide Extensions` list contains the current deployments. The `Component Properties` can be updated after deployment. SharePoint 2019 doesn't have a similar list, most likely due to SP2019 not supporting global deployments of extensions.

### [[Next Step|Step 8]]
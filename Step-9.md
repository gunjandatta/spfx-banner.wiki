### [[Previous Step|Step 8]]

# Create SharePoint 2019 WSP

This step is only for SharePoint 2019 environments that want to deploy the SPFx solution globally.

## Issue

Currently, SharePoint 2019 only supports global deployments of SPFx WebParts. The issue is the associated web feature that will not be automatically enabled.

## Solution

Since the issue is related to an associated CustomAction, we can create a simple WSP solution that is deployed to the On-Premise farm targeting a Web Application. This will ensure the CustomAction is available on all webs.

## Create Visual Studio Project

This section will walkthrough creating the WSP solution for the SharePoint 2019 environment.

### Create the SharePoint 2019 C# Empty Project

Create the Visual Studio project. Use the `SharePoint 2019 C# Empty` project.

![Create VS Project](https://github.com/gunjandatta/spfx-banner/wiki/images/create-vs-project.png)

Set the name of the solution and location for the project.

![Configure VS Project](https://github.com/gunjandatta/spfx-banner/wiki/images/configure-project.png)

Ensure the `Deploy as a farm solution` is selected.

![Deploy as Farm Solution](https://github.com/gunjandatta/spfx-banner/wiki/images/deploy-as-farm-solution.png)

### Add Empty Elements Item

Right-click on the solution and add a `New Item`. Select the `Empty Element` type.

![Add Empty Element](https://github.com/gunjandatta/spfx-banner/wiki/images/add-empty-element.png)

Reference the `./sharepoint/assets/elements.xml` file from the SPFx solution and copy the CustomAction element.

```xml
<CustomAction
    Title="GlobalBanner"
    Location="ClientSideExtension.ApplicationCustomizer"
    ClientSideComponentId="3aac44bc-f81b-4650-966e-841358885d9c"
    ClientSideComponentProperties="{&quot;webUrl&quot;:&quot;/sites/dev&quot;,&quot;fileUrl&quot;:&quot;siteassets/banner.json&quot;}">
</CustomAction>
```

Paste this element inside the elements.

![Elements](https://github.com/gunjandatta/spfx-banner/wiki/images/add-custom-action.png)

### Update Features

Double-click the features and ensure the elements is added to it. Next, set the scope to `WebApplication`.

![Update Feature Scope](https://github.com/gunjandatta/spfx-banner/wiki/images/update-feature-scope.png)

### Build & Package Solution

Right-click on the project and select `Publish...`. Select the location to store the file and click on `Publish`.

![Publish Solution](https://github.com/gunjandatta/spfx-banner/wiki/images/publish-wsp.png)

## Deploy Solution

Run the `SharePoint Management Shell` as an admin and run the following command to add the solution to the farm.

```powershell
Add-SPSolution -LiteralPath C:\code\GlobalBanner\GlobalBanner.wsp
```

Run the following command to install the solution.

```powershell
Install-SPSolution -Identity {Solution GUID} -GACDeployment
```

The solution has the "Automatically Activate" option set, but if you choose to not enable this then you will need to deploy the solution. This may take a minute to complete.

## Test Solution

Access a site that isn't defined in the configuration and validate the default banner.

![Demo 1](https://github.com/gunjandatta/spfx-banner/wiki/images/demo-2019-1.png)

Access a site that is defined in the configuration and validate the default banner.

![Demo 2](https://github.com/gunjandatta/spfx-banner/wiki/images/demo-2019-2.png)
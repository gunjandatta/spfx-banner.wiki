# Create the SPFx project

We will be using [Node Package Manage](https://www.npmjs.com/) to manage our libraries.

### Create the Project Folder

Create the project folder, by running the following command:

```
mkdir spfx-banner
cd spfx-banner
```

### Create the SPFx Application Customizer Extension

```
yo @microsoft/sharepoint
```

Enter the following options: _(Use default option if not displayed below)_

* Solution Name: **spfx-forms**
* Baseline Package Target: **SharePoint 2019 onwards, including SharePoint Online**
* Location: **Use current folder**
* Allow tenant deployment: **Yes**
* Type of Solution: **Extension**
* Type of Extension: **Application Customizer**
* Application Customizer Name: **GlobalBanner**

## Update Build Process

### package.json

Update the SPFx package.json build process to include a package option.

```json
{
    "scripts": {
        "build": "gulp bundle",
        "clean": "gulp clean",
        "package": "gulp clean && gulp build --ship && gulp bundle --ship && gulp package-solution --ship",
        "test": "gulp test"
    },
}
```

## Add SharePoint Framework

Run the following command to add the [gd-sprest](https://github.com/gunjandatta/sprest) library.

```
npm i --save gd-sprest
```

### [[Next Step|Step 2]]
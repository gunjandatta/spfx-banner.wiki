### [[Previous Step|Step 2]]

# Banner Configuration

A global banner solution will need to be linked to a list or configuration file. For this example, I'm going to use a configuration JSON file to store banner information. I will keep it simple for this example, but this is very helpful for storing hard-coded information for the admin to update without the need to make code updates and redeployments.

## Configuration File

The configuration file will be an object where the key is a string set to the relative url of a site. This will allow admins to customize the banner for specific sites, otherwise it will use default values.

```ts
// Banner Configuration for a Site
export interface ISiteConfiguration {
  color?: string;
  html?: string;
}
```

## Sample Configuration File (./banner.json)

Below is an example of the configuration file we will use for this example. Create this file and save it to the root of the project.

```json
{
  "/sites/dev": {
    "color": "red",
    "html": "<b>Highly Classified</b> This is a super secret site."
  }
}
```

## Update Strings

The `strings` constant will need to be updated. We are going to use this for logging. This is just an example, but it's important to understand the use of hardcoding values in the solution.

### src/extensions/globalBanner/loc/en-us.js

We will use the same value, but this is the location where you will add the static values used in the solution.

```js
define([], function() {
  return {
    "CACHE_KEY": "GlobalBannerApplicationCustomizer",
    "LOG_KEY": "GlobalBannerApplicationCustomizer",
    "Title": "GlobalBannerApplicationCustomizer"
  }
});
```

### src/extensions/globalBanner/loc/myStrings.d.ts

The intellisense will need to be defined for the strings object.

```ts
declare interface IGlobalBannerApplicationCustomizerStrings {
  CACHE_KEY: string;
  LOG_KEY: string;
  Title: string;
}

declare module 'GlobalBannerApplicationCustomizerStrings' {
  const strings: IGlobalBannerApplicationCustomizerStrings;
  export = strings;
}
```

### [[Next Step|Step 4]]
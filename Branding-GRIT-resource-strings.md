GRIT (Google Resource and Internationalization Tool) is Chromium's solution to define resources (strings, icons, etc.) to be displayed to the user with localization.

Resource strings are stored in `.grd(p)` files throughout the codebase. Further, localizations of each resource string are stored in `.xtb` files (one file per locale per `.grd` file). These strings are the source of most locations that need to be branded when creating a fork of Chromium.

This document describes Rebel's automated process for branding resource strings and their localizations.

## Localization overview

For quick reference, the format of a resource string in a `.grd(p)` file is:

```xml
<message name="IDS_PRODUCT_NAME" desc="The Chrome application name">
  Chromium
</message>
```

And the format of the localization of this string in an `.xtb` file (using the `es` locale as an example) is:

```xml
<translation id="7337881442233988129">Chromium</translation>
```

The important piece that matches translated strings to the resource string is the translation ID (`7337881442233988129` above). This is essentially a hash of the resource string and some of the attribute values in the `<message>` tag. This means is that any change to the resource string invalidates the localization, because the hash of the resource string will of course change as well. Therefore, when branding a resource string, it is important to also generate new localizations and translation IDs that match the new hash.

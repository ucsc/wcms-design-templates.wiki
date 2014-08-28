An explanation of HTML `<head>` region assignments.

## 1. **UNIFORM HTML HEAD**

This is assigned at the template-level. It should not be altered. This region contains the assets and information requires at the GLOBAL level for all UC Santa Cruz web pages.

## 2. **LOCAL HTML HEAD**

This region should contain assets required at the SITE level. For instance, if a site uses a special stylesheet for some reason, you would include a link to that stylesheet in this region, at the configuration set level.

## 3. **PAGE HTML HEAD**

This region should contain assets for this particular page-type. For instance, if this is a Gallery Page, include Fancybox scripts and CSS. This should be assigned at the `configuration set` level, but use *global* blocks.[^1]

## 4. **CUSTOM HTML HEAD**

This region is for assigning assets at the page-level. Perhaps this *particular page* needs some custom code in the `<head>`. You can assign a code block to this region and it will load inside of the HTML head. Use this region sparingly and conservatively.  

[^1]: This
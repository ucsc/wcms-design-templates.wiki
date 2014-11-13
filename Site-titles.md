## Problem

- Currently, site titles are in either an `<h1>` or `<p>` tag. It is arbitrary, depending on the site. Earlier sites used the `h1` and later sites use `p`.
- **All** site titles should be in an `h1` on the homepage and a `p` on interior pages (because the page title is the `h1` on interior pages).

## Complications

- Site titles have custom classes which change their font-size, this functionality will need to stay in place.
- Since the current site-title XHTML blocks do not have a connected data definition, I'm not sure if they can be accessed via a format.

## Logic

- Create a format and attach it to the region where the site-title block is assigned.
- The format does four things:
  1. Stores the plain text site title in a variable.
  2. Stores the custom font-size class in a variable.
  3. Checks the path of the current page (`/index` or not `/index`).
  4. If the current page path is `/index`, output an `h1` with the site title. Otherwise, output a `p`.

## Status

Need to verify the second complication. If true, we will likely have to use a different technique to fix this issue (create a data definition block).


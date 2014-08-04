Capturing things to change on a site-by-site basis, **after** launch.

1. Wrapper of site titles (standardize on a `<p>`, remove naked titles and titles in `<h1>`).
2. Remove `local-html-head` from data definition.
3. "Quicklinks" links and dropdowns should be in an actual `<a>` tag and not a `<span>` ([accessibility][1]).

### Consider

- Standardizing the wrapper elements for footer links? This could easily be done with a data definition and format.

[1]: http://simplyaccessible.com/article/keyboard-superhero/
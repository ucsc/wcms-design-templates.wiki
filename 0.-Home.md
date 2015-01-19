## Changes to templates, formats, and blocks 

See the [templates page](_pages/) for the list of changes to each templates, formats, and blocks.

## Research and Philosophy

### Accessibility
1. [Simple Accessibility Testing][sutton] - Marcy Sutton on how she tests for accessibility.
1. [The Truth About Multiple H1 Tags in the HTML5 Era][h1s] - Multiple h1s on a page are now recommended. They should be the first heading inside of "sectioning" elements, such as `<section>`, `<article>`, `<header>`, `<aside>`, etc.
2. ["Click here" and other link text][links] - Why "Click here" and "More" is bad.
3. [Making Accessible Links][links2] - Best practices for accessible links.
4. [Basic accessibility checklist][checklist]

[sutton]: http://substantial.com/blog/2014/07/22/how-i-audit-a-website-for-accessibility/
[h1s]: http://webdesign.tutsplus.com/articles/the-truth-about-multiple-h1-tags-in-the-html5-era--webdesign-16824
[links]: http://www.jimthatcher.com/news-061607.htm
[links2]: http://www.sitepoint.com/15-rules-making-accessible-links/
[checklist]: http://a11yproject.com/checklist.html

### Performance

1. [A baseline approach to performance audits][aerotwist] - A simple starter for evaluating page performance

[aerotwist]: http://aerotwist.com/blog/my-performance-audit-workflow/

#### Baseline results from performance testing:

- Results from [Web Page Test](http://www.webpagetest.org/result/140306_0S_6PV/)
- Results from [Google Pagespeed Insights](http://developers.google.com/speed/pagespeed/insights/?url=www.ucsc.edu&tab=mobile):

|Mobile|Desktop|
| --- | --- |
|55/100|69/100|

**Should Fix**:

- Eliminate render-blocking JavaScript and CSS in above-the-fold content.
- Leverage browser caching

**Consider Fixing**:

- Enable compression
- Prioritize visible content
- Optimize images
- Minify JavaScript
- Minify CSS
- Minify HTML

### Philosophy

1. [The Web Continuum][adactio] - Jeremy Keith describing the continuum of support for browsers. Start with the modern browsers and create reasonable/rational fall backs for the browsers that are behind in functionality. _Everyone gets the content_, but not necessarily the advanced features.
2. [Accessibility][pastry-box]:

> "Technology in general, and the web specifically, has enabled people with disabilities to do today what was either extremely difficult or even impossible twenty years ago. However, a gulf still exists between these users' experiences and what we as the designers and builders of the web assume is the way our projects will be perceived."

[adactio]: http://adactio.com/journal/6692/
[pastry-box]: https://the-pastry-box-project.net/kevin-miller/2014-february-24
1. December 14, 2017, 11:30am

## 1. `site-header` region
1. Inside `page-top` div, Add divs with `page-top-left` and `page-top-right` classes.
2. Add logo region into `page-top-left`. Don’t include in home environment pages.
3. Move `search` div and `UNIFORM CAMPUS HOME LINKS` region into `page-top-right` div.

Goes from:
````html
<div class="row page-top">

    <ul id="topNav">
        <li class="ucscHome"><a href="https://www.ucsc.edu">University Home</a></li>
        <li><a href="https://my.ucsc.edu" title="Go to the MyUCSC portal">MyUCSC</a></li>
        <li><a href="https://www.ucsc.edu/tools/people.html" title="Find People - UCSC People Search">People</a></li>
        <li><a href="https://www.ucsc.edu/tools/calendars.html" title="View UCSC events, academic, and administrative calendars">Calendars</a></li>
        <li><a href="https://www.ucsc.edu/tools/azindex.html" title="A to Z index of important links">A-Z Index</a></li>
    </ul>
  
    <div class="search" role="search">
        <!-- Google Custom Search -->
        <form action="/search.html" id="cse-search-box-site">
            <div>
                <label class="hide" for="search-site">Search</label>
                <input class="query" id="search-site" name="q" placeholder="Search this Site" type="text" />
                <input class="srchBtn" type="submit" />
            </div>
        </form>
        <!-- end Google Custom Search -->
    </div>

</div>

<div class="row names">
    <div class="campus-name">
        <a class="campus-logo" href="https://www.ucsc.edu/index.html" id="logo">UC Santa Cruz</a> <a class="mobile-menu" href="#mainNav">Menu</a>
    </div>
    <div class="site-name">
        <p><a href="index.html" title="History Department Home">History</a></p>
    </div>
</div>
````


To:
````html
<div class="page-top">
  <div class="row">

    <div class="page-top-left">
      <a class="campus-secondary" href="https://www.ucsc.edu/index.html" id="logo">UC Santa Cruz</a>
    </div>

    <div class="page-top-right">

      <ul id="topNav">
        <li><a href="http://my.ucsc.edu" title="Go to the MyUCSC portal">MyUCSC</a></li>
        <li><a href="tools/people.html" title="Find People - UCSC People Search">People</a></li>
        <li><a href="tools/calendars.html" title="View UCSC events, academic, and administrative calendars">Calendars</a></li>
        <li><a href="tools/azindex.html" title="A to Z index of important links">A-Z Index</a></li>
      </ul>

      <div class="search" role="search">
        <div>
          <!-- Google Custom Search -->
          <form action="/search" id="cse-search-box">
            <input name="ie" type="hidden" value="UTF-8">
            <label class="hide" for="q">Search</label>
            <input class="query" id="q" name="q" type="text" value="Search UCSC">
            <input class="srchBtn" type="submit" value="Search">
          </form>
          <!-- end GCS -->
        </div>
      </div>

    </div>

  </div>
</div>
````


## 2. Site titles
- [ ] Typographic adjustments need to be done on a site-by-site level.
- [ ] Use Javascript to wrap `&` and `and` in spans on page load, rather than manual changes to WCMS.
- [ ] Or add a format to each to search and wrap `span` tags around special characters.


## 3. Footer region
1. Add divs and classes: `footer-right` and `footer-left`, and `sub-footer` into `.row` > `#footer`.
2. Move regions into those areas.
3. Check for where important classes are added. Make sure they aren’t in the blocks themselves.

****

### Possible development
1. A data definition block for social media links so we can standardize the look of those links using Font Awesome. Would require:
	1. We create the block on site-by-site prior to implementation.
	2. Site owners configure their blocks, then we would assign it during transition.
2. Bundle javascript into single file and include on all pages.
3. Data Definition for home page billboards changes


### Out of scope
* **Changes to search**. This sets us up to make changes to search, but combining all search results into a single page requires design and development of acted search results. It is out of scope for this project.
* Add **Google Translate** to templates.
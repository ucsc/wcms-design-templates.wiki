## 1. `page-top` region
1. Inside `page-top` div, create two divs: `.page-top-left` and `.page-top-right`.
2. Move `.search` and the `UNIFORM CAMPUS HOME LINKS` region into `.page-top-right`.
4. Inside `.site-header`, after `.page-top`, create another div: `.main-header`.
5. Move the `row names` div and `row main-navigation` div inside `.main-header` div.
6. Change the class of the `site-name` div to `secondary-name`.
7. Add the mobile menu link HTML `<a class="mobile-menu" href="#mainNav"></a>` beneath the `DEPARTMENT TITLE` region.

Goes from:
````html

<div class="site-header" role="banner">

  <div class="row page-top">
    <system-region name="UNIFORM CAMPUS LINKS"/>
    <div class="search" role="search">
      <system-region name="SEARCH"/>
    </div>
  </div>

  <div class="row names">
    <div class="campus-name">
      <system-region name="UNIFORM CAMPUS LOGO"/>
    </div>
    <div class="site-name">
      <system-region name="DEPARTMENT NAME"/>
    </div>
  </div>

  <div class="row main-navigation" role="navigation">
    <system-region name="MAIN NAV"/>
  </div>

</div>

````


To:
````html

<div class="site-header" role="banner">

  <div class="page-top">
    <div class="row">

      <div class="page-top-left">
        <system-region name="UNIFORM CAMPUS HOME LOGO"/>
      </div>
      
      <div class="page-top-right">
        <system-region name="UNIFORM CAMPUS HOME LINKS"/>     
        <div class="search" role="search">
          <system-region name="SEARCH"/>
        </div>
      </div>

    </div>                   
  </div>
  
  <div class="main-header">
    
    <div class="row names">
      <div class="secondary-name">
        <system-region name="DEPARTMENT NAME"/>
        <a class="mobile-menu" href="#mainNav"></a>
      </div>  
    </div>

    <div class="row main-navigation" role="navigation">
      <system-region name="MAIN NAV"/>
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
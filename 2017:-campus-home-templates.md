## 1. `site-header` region changes to:

````html
<div class="site-header" role="banner">

  <div class="page-top">
    <div class="row">
      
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
      <div class="campus-name">
        <system-region name="UNIFORM CAMPUS HOME LOGO"/>
        <a class="mobile-menu" href="#mainNav"></a>
      </div>  
    </div>

    <div class="row main-navigation" role="navigation">
      <system-region name="MAIN NAV"/>
    </div>
    
  </div>
  
  <!-- Remove BREADCRUMBS region from home page templates -->
  <system-region name="BREADCRUMBS"/>

</div>
````


## 2. Footer region changes to:

````html
<div class="main-footer">
  <div class="row" id="footer">
      <div class="footer-left">
          <system-region name="UNIFORM CAMPUS FOOTER"/>
      </div>
      <div class="footer-right">
          <system-region name="FOOTER LINKS"/>
      </div>
  </div>
  <div class="sub-footer row">
      <div class="legal">
        <system-region name="UNIFORM DISCLAIMERS"/>
        <system-region name="UNIFORM SERVER META"/>
      </div>
  </div>   
</div>

````

## 3. Assign the global format to the `FOOTER LINKS` region.

- In the `FOOTER LINKS` region, script will assign the `footer` block. 

## 4. Assign the campus footer address block to the `UNIFORM CAMPUS FOOTER` region.

- `_library/global/blocks/uniform-campus-footer`
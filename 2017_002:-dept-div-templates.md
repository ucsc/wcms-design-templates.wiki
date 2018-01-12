## 1. `site-header` area goes from:

````html

<div class="site-header" role="banner">
    <div class="row page-top">
        <system-region name="UNIFORM CAMPUS LINKS" />
        <div class="search" role="search">
            <system-region name="SEARCH" />
        </div>
    </div>
    <div class="row names">
        <div class="campus-name">
            <system-region name="UNIFORM CAMPUS LOGO" />
        </div>
        <div class="site-name">
            <system-region name="DEPARTMENT NAME" />
        </div>
    </div>
    <div class="row main-navigation" role="navigation">
        <system-region name="MAIN NAV" />
    </div>
</div>

````


to:

````html


<div class="site-header" role="banner">

    <div class="page-top">
      <div class="row">

        <div class="page-top-left">
          <system-region name="UNIFORM CAMPUS LOGO" />
        </div>

        <div class="page-top-right">
          <system-region name="UNIFORM CAMPUS LINKS" />
          <div class="search" role="search">
            <system-region name="SEARCH" />
          </div>
        </div>

      </div>
    </div>

    <div class="main-header">

      <div class="row names">
        <div class="secondary-name">
          <system-region name="DEPARTMENT NAME" />
          <a class="mobile-menu" href="#mainNav"></a>
        </div>
      </div>

      <div class="row main-navigation" role="navigation">
        <system-region name="MAIN NAV" />
      </div>

    </div>

</div>
````


## 2. Footer region goes from:

````html
<div class="row" id="footer">
  <system-region name="FOOTER LINKS"/>
  <system-region name="UNIFORM CAMPUS FOOTER"/>
</div>
````

to: 

````html
 <div id="footer">
    <div class="footer-left">
        <system-region name="UNIFORM CAMPUS FOOTER"/>
    </div>
    
    <div class="footer-right">
        <system-region name="FOOTER LINKS"/>
    </div>
</div>

````

In the `campus-footer` block (or server-side include), add:

````html
<img class="seal" alt="" src="_responsive/images/logos/seal.png">
<div class="address home">
  <div class="location">UC Santa Cruz, 1156 High Street, Santa Cruz, Ca 95064</div>
  <div class="copyright">&#xA9;2017 Regents of the University of California. All Rights Reserved.</div>
</div>
````

## 3. Assign the global format to the `FOOTER LINKS` region.

In the `FOOTER LINKS` region, script will assign the `footer` block. 
## 1. `page-top` region goes from:

````html

<div class="site-header" role="banner">

  <div class="row page-top">
    <system-region name="UNIFORM CAMPUS HOME LINKS"/>
    <div class="search" role="search">
      <system-region name="SEARCH"/>
    </div>
  </div>

  <div class="row names">
    <div class="campus-name">
      <system-region name="UNIFORM CAMPUS HOME LOGO"/>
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

</div>
````


## 2. Footer region

1. Add divs and classes: `footer-right` and `footer-left`, and `sub-footer` into `.row` > `#footer`.
2. Move regions into those areas.
3. Check for where important classes are added. Make sure they aren’t in the blocks themselves.

Goes from:

````html
<div class="row" id="footer">
    
    <p class="links">
      <a href="feedback/index.html">Feedback</a>
    </p>
    
    <p class="address home">UC Santa Cruz, 1156 High Street, Santa Cruz, Ca 95064
        <br/> &#169;2017 Regents of the University of California. All Rights Reserved.
    </p>

    <p class="social-media">
      <a class="icon icon-twitter" href="http://twitter.com/ucsc">Twitter</a> 
      <a class="icon icon-instagram" href="http://instagram.com/ucsc">Instagram</a> 
      <a class="icon icon-facebook" href="http://www.facebook.com/ucsantacruz">Facebook</a> 
      <a class="icon icon-youtube" href="http://youtube.com/ucsantacruz">YouTube</a> 
      <a class="icon icon-linkedin" href="http://www.linkedin.com/groups?home=&amp;gid=102708">LinkedIn</a>
    </p>

</div>
````
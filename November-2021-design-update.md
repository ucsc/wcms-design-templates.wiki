(Work completed at 5:56 p.m. on 11/04/2021)

## 1. Remove block assignment from campus home templates

In `_library/campus-home/templates/`, remove `2021-rebrand` block assignment from `CUSTOM HTML HEAD` region in all campus home environment templates:

- [x] Home Page
- [x] Landing Page
- [x] Left Navigation Page
- [x] Right Column Page
- [x] Single Column Page 	 	

## 2. Update internal and external global HTML head

Internal: In `_library/global/blocks/uniform-campus-html-head`, replace everything inside `[system-view:internal]` with the code below.

````html
<link rel="dns-prefetch" href="https://webassets.ucsc.edu"/>
<meta charset="UTF-8"/>
<meta content="IE=edge" http-equiv="X-UA-Compatible"/>
<meta content="width=device-width, user-scalable=yes, initial-scale=1.0, minimum-scale=1.0" name="viewport"/>
<link href="https://www.ucsc.edu/favicon.ico" rel="shortcut icon"/>
<link href="https://www.ucsc.edu/apple-touch-icon.png" rel="apple-touch-icon"/>

<link href="https://webassets.ucsc.edu/css/ucsc.css?v=4.0.0" rel="stylesheet" type="text/css" media="all"/>
<script src="https://webassets.ucsc.edu/js/modernizr.js" type="text/javascript"></script>
<script src="https://webassets.ucsc.edu/lib/jquery/dist/jquery.js" type="text/javascript"></script>
<script async="async" src="https://webassets.ucsc.edu/js/main.js?t=20210315124600" type="text/javascript"></script>
<script defer="true" src="https://use.fontawesome.com/releases/v5.0.6/js/all.js"></script>
````

External: In `static/_include/global-html-head.html`, replace all of the HTML code with the code below, **then publish the file**.

````html
<link rel="dns-prefetch" href="https://webassets.ucsc.edu"/>
<meta charset="UTF-8"/>
<meta content="IE=edge" http-equiv="X-UA-Compatible"/>
<meta content="width=device-width, user-scalable=yes, initial-scale=1.0, minimum-scale=1.0" name="viewport"/>
<link href="https://www.ucsc.edu/favicon.ico" rel="shortcut icon"/>
<link href="https://www.ucsc.edu/apple-touch-icon.png" rel="apple-touch-icon"/>

<link href="https://webassets.ucsc.edu/css/ucsc.css?t=20210503230646" rel="stylesheet" type="text/css" media="all"/>
<script src="https://webassets.ucsc.edu/js/modernizr.js" type="text/javascript"></script>
<script src="https://webassets.ucsc.edu/lib/jquery/dist/jquery.js" type="text/javascript"></script>
<script async="async" src="https://webassets.ucsc.edu/js/main.js?t=20210315124600" type="text/javascript"></script>
<script defer="true" src="https://use.fontawesome.com/releases/v5.0.6/js/all.js"></script>
````

## 3. Update Fancybox and Billboard code blocks

In `_library/global/blocks/features/fancybox`, replace **all** of the code with:

````html
<link href="//webassets.ucsc.edu/lib/fancybox/source/css/jquery.fancybox.css" rel="stylesheet" type="text/css"/>
<script charset="utf-8" src="//webassets.ucsc.edu/lib/fancybox/source/js/jquery.fancybox.pack.js" type="text/javascript"></script>
<script charset="utf-8" src="//webassets.ucsc.edu/js/fancybox.init.js" type="text/javascript"></script>
````

In `_library/global/blocks/features/billboards`, replace **all** of the code with:

````html
<link href="//webassets.ucsc.edu/lib/owlcarousel/owl-carousel/owl.carousel.css" rel="stylesheet" type="text/css"/>
<link href="//webassets.ucsc.edu/lib/owlcarousel/owl-carousel/owl.transitions.css" rel="stylesheet" type="text/css"/>
<script src="//webassets.ucsc.edu/lib/owlcarousel/owl-carousel/owl.carousel.min.js" type="text/javascript"></script>
<script src="//webassets.ucsc.edu/js/billboards.init.js" type="text/javascript"></script>
````

## Housekeeping

1. Delete `fancybox-test` and `features-instructions` blocks from `_library/global/blocks/features`
2. Check stats after the next all-sites publish (not required for this project) and remove `_responsive` directory from `static` site.
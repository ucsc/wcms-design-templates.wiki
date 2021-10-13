## 1. Update global HTML head include file

In `static/_include/global-html-head.html`, replace all of the HTML code with:

````html
<link rel="dns-prefetch" href="https://webassets.ucsc.edu"/>
<meta charset="UTF-8"/>
<meta content="IE=edge" http-equiv="X-UA-Compatible"/>
<meta content="width=device-width, user-scalable=yes, initial-scale=1.0, minimum-scale=1.0" name="viewport"/>
<link href="https://www.ucsc.edu/favicon.ico" rel="shortcut icon"/>
<link href="https://www.ucsc.edu/apple-touch-icon.png" rel="apple-touch-icon"/>

<link href="https://webassets.ucsc.edu/css/ucsc.css?t=20210503230646" rel="stylesheet" type="text/css" media="all"/>
<script src="https://webassets.ucsc.edu/lib/modernizr/modernizr.js" type="text/javascript"></script>
<script src="https://webassets.ucsc.edu/lib/jquery/dist/jquery.js" type="text/javascript"></script>
<script async="async" src="https://webassets.ucsc.edu/js/main.js?t=20210315124600" type="text/javascript"></script>
<script defer="true" src="https://use.fontawesome.com/releases/v5.0.6/js/all.js"></script>
````
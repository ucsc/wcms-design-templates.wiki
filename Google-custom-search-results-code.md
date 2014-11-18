- Google has changed the code used to embed search results on pages.
- Newer Custom Search Engines (CSE) need to use the new embed code.
- Google no longer allows new CSEs to use `<iframe>` to show results.
- News CSEs are blocked from using iframes because the [X-Frame-Options http header][moz] is set to `SAMEORIGIN`.

Examples:
- [Old code][old] still works for old CSEs
- [New code][new] works with **all** CSEs

To update search pages in Cascade, use the code below (replace the `cx` variable with the ID for your site):

````javascript
<div>&#160;<!--#START-CODE

<script>
  (function() {
    var cx = '011478904981149628265:evins_rrh0e';
    var gcse = document.createElement('script');
    gcse.type = 'text/javascript';
    gcse.async = true;
    gcse.src = (document.location.protocol == 'https:' ? 'https:' : 'http:') +
        '//www.google.com/cse/cse.js?cx=' + cx;
    var s = document.getElementsByTagName('script')[0];
    s.parentNode.insertBefore(gcse, s);
  })();
</script>
<gcse:searchresults-only></gcse:searchresults-only>

#END-CODE--></div>

````

## Notes

1. Our setup will not print the code unless there is HTML in the wysiwyg box. So, I've added a `<div>` and a non-breaking space.
2. Rather than an iframe, this code prints the results with Javascript.
3. This means the results are now affected by the rules in **our stylesheet**.

[moz]: https://developer.mozilla.org/en-US/docs/Web/HTTP/X-Frame-Options
[old]: http://news.ucsc.edu/search/?cx=011478904981149628265%3Aevins_rrh0e&cof=FORID%3A10&ie=UTF-8&q=blumenthal&x=0&y=0
[new]: http://news.ucsc.edu/search/cse-new.html?cx=011478904981149628265%3Aevins_rrh0e&cof=FORID%3A10&ie=UTF-8&q=blumenthal&x=0&y=0
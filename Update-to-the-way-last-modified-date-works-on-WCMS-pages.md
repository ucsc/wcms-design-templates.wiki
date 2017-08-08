On August 8, 2017, we updated the "last modified" date at the bottom of every WCMS page works. Previously, it used the Apache server directive "LAST_MODIFIED" to print the date on the page. However, that date would reflect the last time the page was published, not modified. We wanted the last modified date to reflect an edit to the page, not just a publish.

This code uses Cascade's "last-modified" value to more accurately show when a page was last edited, instead of when it was last published.  

### Process
1. Remove the last-modified code from the uniform disclaimers block
2. Create the format with the new last-modified code inside
3. Add the region to each template and assign the appropriate block/format combination to the new region.


###  1. Change code for the disclaimers block to remove the last-modified and IP address code
````html
<ul class="legal">
  <li><a href="http://academicaffairs.ucsc.edu/accreditation/">Accreditation</a></li>
  <li><a href="http://diversity.ucsc.edu/eeo-aa/images/non-discrimination.pdf">Non-Discrimination&#160;Policy</a></li>
  <li><a href="http://www.ucsc.edu/about/employment.html">Employment</a></li>
  <li><a href="http://its.ucsc.edu/terms/">Privacy&#160;Policy&#160;&amp;&#160;Terms&#160;of&#160;Use</a></li>
  <li><a href="http://safe.ucsc.edu">Sexual&#160;Violence&#160;Prevention&#160;&amp;&#160;Response</a></li>
</ul>
````

###  2. Create a Velocity format for the new `last-modified-date`
````
## Get the last modified date text from the current page
#set ( $lm = $_XPathTool.selectSingleNode($contentRoot, "//last-modified").text)
## Create a date object from the $lm variable
#set ($pubDate = $_DateTool.getDate($lm))
## Format the date from the $pubDate variable
#set ($modDate = $_DateTool.format('MMMM d, y', $pubDate))
## Output the HTML for this region
<p class="page-meta">
    Last modified: ${modDate}  <span class="check-ip"><!--#echo var="SERVER_ADDR" --></span>
</p>
````

###  Add new region to each Cascade template
````xml
<system-region name="UNIFORM SERVER META"/>
````









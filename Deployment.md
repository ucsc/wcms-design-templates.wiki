## 1. Add/update Data Definitions:

- [x] Add  _library/Global/script-and-style-chooser
- [x] Update the billboard `<group>` in
	- _library/Data Definitions/Campus Home Environment/home-page
	- _library/Data Definitions/Department or Division/Department or Division Home
- [x] Update title `<group>` in
        - _library/Data Definitions/Campus Home Environment/landing-page
- [ ] Remove background image chooser (for Enjoy the View) from home environment Data Definitions 

## 2. Add static files to the static site. 

- [x] Run `gulp build` inside the repo.
- [x] Upload ./static/_responsive.zip to `site://static/_responsive` and publish it.
- [x] Be sure to upload the zip *inside* the _responsive folder.

## 3. Create new blocks in _library/global.

- blocks/features:
	- [x] billboards (text)
	- [x] fancybox (text)
	- [x] feature-instructions (text)
- blocks:
	- [x] uniform-campus-head (text)
	- [x] uniform-home-page-head (xhtml, w/chooser dd)
		- [x] Choose billboards and fancybox
	- [x] uniform-gallery-page-head (xhtml, w/chooser dd)
		- [x] Choose fancybox

## 4. Create new global formats.

- _library/global/formats:
	- [x] billboards
	- [x] breadcrumbs -> Breadcrumbs.xsl
	- [x] region-reset
	- [x] region-block-chooser

## 5. Update templates and region assignments.

1. Campus Home Templates:
  - [x] Campus Home
  - [x] Campus Landing
  - [x] Campus Left Column
  - [x] Campus Right Column (960 Right Column Page replaces with updated HTML)
  - [x] Campus Single Column

2. Campus News Templates:
  - Notes:
    - [x] Created `department title` block.
    - [x] Assigned `search`, `main nav`, and `title` regions at the template level.

3. Department/Division Templates:
  - [x] PHP Class Schedule (rename to `Department PHP Class Schedule Left Column Page`)
  - [x] PHP Course Content (rename to `Department PHP Course Left Column Page`)
  - [x] PHP Left Column (rename to `Department PHP Left Column Page`)
  - [x] PHP Single Column (rename to `Department PHP Single Column Page`)
  - [x] Single Column (rename to `Department Single Column Page`)
  - [x] Left Column (rename to `Department Left Column Page`)
  - [x] Simple Home Page (rename to `Department Right Column Page`)
  - [x] Department Home (rename to `Department Home Page`)
  - [x] Division Home (rename to `Division Home Page`)
  - [x] News Article (rename to `News Article Page`)

## 6. Update logo blocks
 - [x] _library/campus-home/blocks/xhtml/common/campus-home-logo
 - [x] _library/dept-division/blocks/xhtml/common/header-logo

## 7. Update formats
 - [x] Campus Home and news formats
 - [x] Dept-Division formats

****

End of day 1.

****

## 8. Global Search and Replace
 - [x] Change Fancybox references across all blocks on all sites.

## 9. Check special configuration stuff
 - [ ] Campus home feature pages

## Prior to finish (do very last, could affect live sites)

Since these files affect the live pages, these modifications should be made last. 

 - [X] Modify one PHP include file on server (Tom, 8/29).
 - [ ] Modify soc.css and catalog.css (possibly not needed?)



## Sites

- News
 - [x] Create `department-title` block.
 - [x] Create search block.
 - [x] Assign main-nav, search, top-links regions

- WWW: 
- [ ] Features area, remove all but one of `article-list-by-page-metadata` and move it to `_library/campus-home/formats/features-article-list`. 
	- [ ] Add `image-right` to the archive-list ul. Reassign these regions on the features pages.
	- [x] REMOVE `Right Column Page` template #notused
	- [x] Rename 960 Right Column to just Right Column Page
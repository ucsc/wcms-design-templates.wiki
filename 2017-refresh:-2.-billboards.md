Home page billboards get a few extra colors to choose from when selecting slide color themes. This change does not require changes to the format.

### 1. _Library: Data Definitions: Campus Home Environment/home-page

````xml

<system-data-structure>
  <asset identifier="background" label="Background Image" type="file"/>
  <text identifier="billboards-random" label="Show billboard images in random order?" type="checkbox">
    <checkbox-item value="Yes"/>
  </text>
  <group identifier="billboards" label="Billboard Image" multiple="true">
    <text identifier="headline" label="Headline"/>
    <text help-text="Limit to 250 characters" identifier="teaser" label="Teaser text" multi-line="true"/>
    <asset identifier="image" label="Image (1080w x 346h)" required="true" type="file"/>
    <text identifier="alt-text" label="Alternate text for image"/>
    <asset identifier="page" label="Internal link" type="page"/>
    <asset identifier="symlink" label="External link" type="symlink"/>
    <text identifier="url" label="Manual URL"/>
    <text help-text="What the user will see." identifier="link-text" label="Link text"/>
    <text default="left" help-text="Choose a layout for your headline
      teaser, and link." identifier="layout" label="Layout style" type="radiobutton">
      <radio-item value="left"/>
      <radio-item value="right"/>
      <radio-item value="top"/>
      <radio-item value="bottom"/>
    </text>
    <text default="blue" help-text="Select a primary color theme" identifier="color" label="Slide color theme" type="radiobutton">
      <radio-item value="blue"/>
      <radio-item value="gold"/>
      <radio-item value="green"/>
      <radio-item value="light-blue"/>
      <radio-item value="lime"/>
      <radio-item value="pink"/>
    </text>
  </group>
  <asset identifier="left-block" label="Middle Row Left Block" render-content-depth="10" type="block"/>
  <asset identifier="center-block" label="Middle Row Center Block" render-content-depth="unlimited" type="block"/>
  <asset identifier="right-block" label="Middle Row Right Block" render-content-depth="unlimited" type="block"/>
</system-data-structure>

````

### 2. _Library: Data Definitions: Department or Division/Department or Division Home

````xml

<system-data-structure>
  <text identifier="billboards-random" label="Show billboard images in random order?" type="checkbox">
    <checkbox-item value="Yes"/>
  </text>
  <group identifier="billboards" label="Billboard Image" multiple="true">
    <text help-text="If using this feature, BOTH Headline AND Teaser text need to be used." identifier="headline" label="Headline - If using this feature, BOTH Headline AND Teaser text need to be used"/>
    <text help-text="Limit to 250 characters" identifier="teaser" label="Teaser text" multi-line="true"/>
    <asset identifier="image" label="Image (1080w x 346h)" required="true" type="file"/>
    <text identifier="alt-text" label="Alternate text for image"/>
    <asset identifier="page" label="Internal link" type="page"/>
    <asset identifier="symlink" label="External link" type="symlink"/>
    <text identifier="url" label="Manual URL"/>
    <text help-text="What the user will see." identifier="link-text" label="Link text"/>
    <text default="left" help-text="Choose a layout for your headline, teaser, and link." identifier="layout" label="Layout style" type="radiobutton">
      <radio-item value="left"/>
      <radio-item value="right"/>
      <radio-item value="top"/>
      <radio-item value="bottom"/>
    </text>
    <text default="blue" help-text="The slide background will be this color." identifier="color" label="Background color" type="radiobutton">
      <radio-item value="blue"/>
      <radio-item value="gold"/>
      <radio-item value="green"/>
      <radio-item value="light-blue"/>
      <radio-item value="lime"/>
      <radio-item value="pink"/>      
    </text>
  </group>
  <asset identifier="left-block" label="Middle Row Left Block" render-content-depth="10" type="block"/>
  <asset identifier="center-block" label="Middle Row Center Block" render-content-depth="unlimited" type="block"/>
  <asset identifier="right-block" label="Middle Row Right Block" render-content-depth="unlimited" type="block"/>
</system-data-structure>

````

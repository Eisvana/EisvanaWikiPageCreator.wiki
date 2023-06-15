## Functions

<dl>
<dt><a href="#locGalaxy">locGalaxy()</a> ⇒ <code>void</code></dt>
<dd><p>Adds region to location sentence</p></dd>
<dt><a href="#addInfo">addInfo()</a> ⇒ <code>undefined</code></dt>
<dd><p>Constructs additional information sentence.</p></dd>
<dt><a href="#appearance">appearance(pageData, input)</a></dt>
<dd><p>Calculate the appearance of a multi-tool based on pageData and assigns it to a given input element.</p></dd>
<dt><a href="#acquirement">acquirement()</a> ⇒ <code>string</code></dt>
<dd><p>Constructs the acquirement sentence.</p></dd>
<dt><a href="#acquirementGallery">acquirementGallery()</a> ⇒ <code>undefined</code></dt>
<dd><p>Handles acquisition gallery images, retrieves type and highlights location, and generates code array.</p></dd>
<dt><a href="#autoMTType">autoMTType()</a> ⇒ <code>void</code></dt>
<dd><p>Automatically switches to Sentinel Pillar when Royal is selected.</p></dd>
<dt><a href="#MTType">MTType()</a> ⇒ <code>void</code></dt>
<dd><p>Shows or hides the size dropdown based on the type of page being displayed and the selected size.</p></dd>
<dt><a href="#hideLocName">hideLocName()</a></dt>
<dd><p>Hides location name input fields if the location is in Space.
Otherwise, shows the location name input fields.</p></dd>
<dt><a href="#hideSrLocName">hideSrLocName()</a></dt>
<dd><p>Hides the input field for the srLoc name if the srLoc includes the word &quot;Space&quot;.
Otherwise, shows the input field.</p></dd>
<dt><a href="#hideCost">hideCost()</a></dt>
<dd><p>Hide cost input element if Sentinel Pillar is selected.
If cost element exists, its <code>value</code> property will be emptied and it will fire the <code>oninput</code> event.</p></dd>
<dt><a href="#hideAddons">hideAddons()</a> ⇒ <code>void</code></dt>
<dd><p>Hides the crystal addons input box if the page type is 'Royal' or 'Sentinel'</p></dd>
<dt><a href="#autoSentinel">autoSentinel(input)</a> ⇒ <code>undefined</code></dt>
<dd><p>Automatically sets the type input of a global element to 'Sentinel'
and hides certain input elements depending on the value of 'input'.</p></dd>
<dt><a href="#albumDescExternal">albumDescExternal()</a> ⇒ <code>string</code></dt>
<dd><p>Returns a string that describes the acquisition status of an album in external mode.</p></dd>
<dt><a href="#albumLinkGen">albumLinkGen()</a> ⇒ <code>string</code></dt>
<dd><p>Generates a link for the multi-tool catalog album based on the pageData properties.</p></dd>
<dt><a href="#generateGalleryArray">generateGalleryArray()</a> ⇒ <code>undefined</code></dt>
<dd><p>Generates an array for use in a gallery. The function uses pageData's location property to determine whether to include
the 'Minor Settlement', 'Sentinel Pillar', and 'Harmonic Camp' locations, or remove them from the array.</p></dd>
</dl>

<a name="locGalaxy"></a>

## locGalaxy() ⇒ <code>void</code>
<p>Adds region to location sentence</p>

**Kind**: global function  
<a name="addInfo"></a>

## addInfo() ⇒ <code>undefined</code>
<p>Constructs additional information sentence.</p>

**Kind**: global function  
<a name="appearance"></a>

## appearance(pageData, input)
<p>Calculate the appearance of a multi-tool based on pageData and assigns it to a given input element.</p>

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| pageData | <code>Object</code> | <p>An object containing multi-tool data such as name, type, and colors.</p> |
| input | <code>HTMLElement</code> | <p>The input element to assign the calculated appearance to.</p> |

<a name="acquirement"></a>

## acquirement() ⇒ <code>string</code>
<p>Constructs the acquirement sentence.</p>

**Kind**: global function  
**Returns**: <code>string</code> - <p>The constructed sentence.</p>  
**Throws**:

- <p>Will throw an error if page data is missing.</p>

<a name="acquirementGallery"></a>

## acquirementGallery() ⇒ <code>undefined</code>
<p>Handles acquisition gallery images, retrieves type and highlights location, and generates code array.</p>

**Kind**: global function  
<a name="acquirementGallery..fillPicObj"></a>

### acquirementGallery~fillPicObj(obj, img, desc) ⇒ <code>undefined</code>
<p>Fills picture object with image and description.</p>

**Kind**: inner method of [<code>acquirementGallery</code>](#acquirementGallery)  

| Param | Type | Description |
| --- | --- | --- |
| obj | <code>Object</code> | <p>An object representing pictures.</p> |
| img | <code>string</code> | <p>An image source.</p> |
| desc | <code>string</code> | <p>A picture description.</p> |

<a name="autoMTType"></a>

## autoMTType() ⇒ <code>void</code>
<p>Automatically switches to Sentinel Pillar when Royal is selected.</p>

**Kind**: global function  
<a name="MTType"></a>

## MTType() ⇒ <code>void</code>
<p>Shows or hides the size dropdown based on the type of page being displayed and the selected size.</p>

**Kind**: global function  
<a name="hideLocName"></a>

## hideLocName()
<p>Hides location name input fields if the location is in Space.
Otherwise, shows the location name input fields.</p>

**Kind**: global function  
<a name="hideSrLocName"></a>

## hideSrLocName()
<p>Hides the input field for the srLoc name if the srLoc includes the word &quot;Space&quot;.
Otherwise, shows the input field.</p>

**Kind**: global function  
<a name="hideCost"></a>

## hideCost()
<p>Hide cost input element if Sentinel Pillar is selected.
If cost element exists, its <code>value</code> property will be emptied and it will fire the <code>oninput</code> event.</p>

**Kind**: global function  
<a name="hideAddons"></a>

## hideAddons() ⇒ <code>void</code>
<p>Hides the crystal addons input box if the page type is 'Royal' or 'Sentinel'</p>

**Kind**: global function  
<a name="autoSentinel"></a>

## autoSentinel(input) ⇒ <code>undefined</code>
<p>Automatically sets the type input of a global element to 'Sentinel'
and hides certain input elements depending on the value of 'input'.</p>

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| input | <code>object</code> | <p>The input element to be checked.</p> |

<a name="albumDescExternal"></a>

## albumDescExternal() ⇒ <code>string</code>
<p>Returns a string that describes the acquisition status of an album in external mode.</p>

**Kind**: global function  
**Returns**: <code>string</code> - <ul>
<li>A string that describes the acquisition status of an album.</li>
</ul>  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| pageData | <code>Object</code> | <p>An object that holds user input values.</p> |
| pageData.axes | <code>string</code> | <p>The axes of the MT location.</p> |
| pageData.acquirement | <code>string</code> | <p>The acquisition instructions of the MT.</p> |

<a name="albumLinkGen"></a>

## albumLinkGen() ⇒ <code>string</code>
<p>Generates a link for the multi-tool catalog album based on the pageData properties.</p>

**Kind**: global function  
**Returns**: <code>string</code> - <ul>
<li>Link for the multi-tool catalog album.</li>
</ul>  
<a name="generateGalleryArray"></a>

## generateGalleryArray() ⇒ <code>undefined</code>
<p>Generates an array for use in a gallery. The function uses pageData's location property to determine whether to include
the 'Minor Settlement', 'Sentinel Pillar', and 'Harmonic Camp' locations, or remove them from the array.</p>

**Kind**: global function  
**Returns**: <code>undefined</code> - <p>Returns an array for use in a gallery.</p>  
**Throws**:

- <code>TypeError</code> <p>If <code>pageData</code> object or <code>location</code> property is not found, a TypeError is thrown.</p>

**Example**  
```js
generateGalleryArray();
```

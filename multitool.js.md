## Functions

<dl>
<dt><a href="#locGalaxy">locGalaxy()</a> ⇒ <code>void</code></dt>
<dd><p>Adds region to location sentence</p>
</dd>
<dt><a href="#addInfo">addInfo()</a> ⇒ <code>undefined</code></dt>
<dd><p>Constructs additional information sentence.</p>
</dd>
<dt><a href="#appearance">appearance(pageData, input)</a></dt>
<dd><p>Calculate the appearance of a multi-tool based on pageData and assigns it to a given input element.</p>
</dd>
<dt><a href="#acquirement">acquirement()</a> ⇒ <code>string</code></dt>
<dd><p>Constructs the acquirement sentence.</p>
</dd>
<dt><a href="#acquirementGallery">acquirementGallery()</a> ⇒ <code>undefined</code></dt>
<dd><p>Handles acquisition gallery images, retrieves type and highlights location, and generates code array.</p>
</dd>
<dt><a href="#autoMTType">autoMTType()</a> ⇒ <code>void</code></dt>
<dd><p>Automatically switches to Sentinel Pillar when Royal is selected.</p>
</dd>
<dt><a href="#MTType">MTType()</a> ⇒ <code>void</code></dt>
<dd><p>Shows or hides the size dropdown based on the type of page being displayed and the selected size.</p>
</dd>
<dt><a href="#hideLocName">hideLocName()</a></dt>
<dd><p>Hides location name input fields if the location is in Space.
Otherwise, shows the location name input fields.</p>
</dd>
<dt><a href="#hideSrLocName">hideSrLocName()</a></dt>
<dd><p>Hides the input field for the srLoc name if the srLoc includes the word &quot;Space&quot;.
Otherwise, shows the input field.</p>
</dd>
<dt><a href="#hideCost">hideCost()</a></dt>
<dd><p>Hide cost input element if Sentinel Pillar is selected.
If cost element exists, its <code>value</code> property will be emptied and it will fire the <code>oninput</code> event.</p>
</dd>
<dt><a href="#hideAddons">hideAddons()</a> ⇒ <code>void</code></dt>
<dd><p>Hides the crystal addons input box if the page type is &#39;Royal&#39; or &#39;Sentinel&#39;</p>
</dd>
<dt><a href="#autoSentinel">autoSentinel(input)</a> ⇒ <code>undefined</code></dt>
<dd><p>Automatically sets the type input of a global element to &#39;Sentinel&#39;
and hides certain input elements depending on the value of &#39;input&#39;.</p>
</dd>
<dt><a href="#albumDescExternal">albumDescExternal()</a> ⇒ <code>string</code></dt>
<dd><p>Returns a string that describes the acquisition status of an album in external mode.</p>
</dd>
<dt><a href="#albumLinkGen">albumLinkGen()</a> ⇒ <code>string</code></dt>
<dd><p>Generates a link for the multi-tool catalog album based on the pageData properties.</p>
</dd>
<dt><a href="#generateGalleryArray">generateGalleryArray()</a> ⇒ <code>undefined</code></dt>
<dd><p>Generates an array for use in a gallery. The function uses pageData&#39;s location property to determine whether to include
the &#39;Minor Settlement&#39;, &#39;Sentinel Pillar&#39;, and &#39;Harmonic Camp&#39; locations, or remove them from the array.</p>
</dd>
</dl>

<a name="locGalaxy"></a>

## locGalaxy() ⇒ <code>void</code>
Adds region to location sentence

**Kind**: global function  
<a name="addInfo"></a>

## addInfo() ⇒ <code>undefined</code>
Constructs additional information sentence.

**Kind**: global function  
<a name="appearance"></a>

## appearance(pageData, input)
Calculate the appearance of a multi-tool based on pageData and assigns it to a given input element.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| pageData | <code>Object</code> | An object containing multi-tool data such as name, type, and colors. |
| input | <code>HTMLElement</code> | The input element to assign the calculated appearance to. |

<a name="acquirement"></a>

## acquirement() ⇒ <code>string</code>
Constructs the acquirement sentence.

**Kind**: global function  
**Returns**: <code>string</code> - The constructed sentence.  
**Throws**:

- Will throw an error if page data is missing.

<a name="acquirementGallery"></a>

## acquirementGallery() ⇒ <code>undefined</code>
Handles acquisition gallery images, retrieves type and highlights location, and generates code array.

**Kind**: global function  
<a name="acquirementGallery..fillPicObj"></a>

### acquirementGallery~fillPicObj(obj, img, desc) ⇒ <code>undefined</code>
Fills picture object with image and description.

**Kind**: inner method of [<code>acquirementGallery</code>](#acquirementGallery)  

| Param | Type | Description |
| --- | --- | --- |
| obj | <code>Object</code> | An object representing pictures. |
| img | <code>string</code> | An image source. |
| desc | <code>string</code> | A picture description. |

<a name="autoMTType"></a>

## autoMTType() ⇒ <code>void</code>
Automatically switches to Sentinel Pillar when Royal is selected.

**Kind**: global function  
<a name="MTType"></a>

## MTType() ⇒ <code>void</code>
Shows or hides the size dropdown based on the type of page being displayed and the selected size.

**Kind**: global function  
<a name="hideLocName"></a>

## hideLocName()
Hides location name input fields if the location is in Space.
Otherwise, shows the location name input fields.

**Kind**: global function  
<a name="hideSrLocName"></a>

## hideSrLocName()
Hides the input field for the srLoc name if the srLoc includes the word "Space".
Otherwise, shows the input field.

**Kind**: global function  
<a name="hideCost"></a>

## hideCost()
Hide cost input element if Sentinel Pillar is selected.
If cost element exists, its `value` property will be emptied and it will fire the `oninput` event.

**Kind**: global function  
<a name="hideAddons"></a>

## hideAddons() ⇒ <code>void</code>
Hides the crystal addons input box if the page type is 'Royal' or 'Sentinel'

**Kind**: global function  
<a name="autoSentinel"></a>

## autoSentinel(input) ⇒ <code>undefined</code>
Automatically sets the type input of a global element to 'Sentinel'
and hides certain input elements depending on the value of 'input'.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| input | <code>object</code> | The input element to be checked. |

<a name="albumDescExternal"></a>

## albumDescExternal() ⇒ <code>string</code>
Returns a string that describes the acquisition status of an album in external mode.

**Kind**: global function  
**Returns**: <code>string</code> - - A string that describes the acquisition status of an album.  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| pageData | <code>Object</code> | An object that holds user input values. |
| pageData.axes | <code>string</code> | The axes of the MT location. |
| pageData.acquirement | <code>string</code> | The acquisition instructions of the MT. |

<a name="albumLinkGen"></a>

## albumLinkGen() ⇒ <code>string</code>
Generates a link for the multi-tool catalog album based on the pageData properties.

**Kind**: global function  
**Returns**: <code>string</code> - - Link for the multi-tool catalog album.  
<a name="generateGalleryArray"></a>

## generateGalleryArray() ⇒ <code>undefined</code>
Generates an array for use in a gallery. The function uses pageData's location property to determine whether to include
the 'Minor Settlement', 'Sentinel Pillar', and 'Harmonic Camp' locations, or remove them from the array.

**Kind**: global function  
**Returns**: <code>undefined</code> - Returns an array for use in a gallery.  
**Throws**:

- <code>TypeError</code> If `pageData` object or `location` property is not found, a TypeError is thrown.

**Example**  
```js
generateGalleryArray();
```

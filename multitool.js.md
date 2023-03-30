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
<dt><a href="#autoRoyal">autoRoyal()</a> ⇒ <code>void</code></dt>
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
<dt><a href="#albumDescExternal">albumDescExternal()</a> ⇒ <code>string</code></dt>
<dd><p>Returns a string that describes the acquisition status of an album in external mode.</p>
</dd>
<dt><a href="#albumLinkGen">albumLinkGen()</a> ⇒ <code>string</code></dt>
<dd><p>Generates a link for the multi-tool catalog album based on the pageData properties.</p>
</dd>
<dt><a href="#generateGalleryArray">generateGalleryArray(None)</a> ⇒ <code>void</code></dt>
<dd><p>Generates an array of strings to be used in the gallery section on a page.</p>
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

<a name="autoRoyal"></a>

## autoRoyal() ⇒ <code>void</code>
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

## generateGalleryArray(None) ⇒ <code>void</code>
Generates an array of strings to be used in the gallery section on a page.

**Kind**: global function  
**Returns**: <code>void</code> - None  

| Param | Type |
| --- | --- |
| None | <code>void</code> | 

**Example**  
```js
generateGalleryArray();
```

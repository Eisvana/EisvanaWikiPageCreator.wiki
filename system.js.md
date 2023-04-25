## Functions

<dl>
<dt><a href="#locationSentence">locationSentence()</a></dt>
<dd><p>Generates a sentence that describes the location of the page.</p>
</dd>
<dt><a href="#planetInputs">planetInputs()</a> ⇒ <code>void</code></dt>
<dd><p>Inserts the planet table into the code.</p>
</dd>
<dt><a href="#addResourceInput">addResourceInput(element, sectionTarget)</a> ⇒ <code>undefined</code></dt>
<dd><p>Adds a new resource input section and updates the global elements list.</p>
</dd>
<dt><a href="#getResourceInputSections">getResourceInputSections(sectionTarget)</a> ⇒ <code>Array.&lt;HTMLElement&gt;</code></dt>
<dd><p>Returns an array of DOM elements that have the attribute &quot;data-resource&quot;
and the attribute &quot;data-planet&quot; that matches the specified &quot;sectionTarget&quot; value.</p>
</dd>
<dt><a href="#getResourceInputSectionCount">getResourceInputSectionCount(inputs)</a> ⇒ <code>number</code></dt>
<dd><p>Returns the count of unique &#39;resource&#39; input sections in the provided array.</p>
</dd>
<dt><a href="#removeResource">removeResource(resourceID)</a> ⇒ <code>void</code></dt>
<dd><p>Removes a specified resource from the page.</p>
</dd>
<dt><a href="#moonSwitch">moonSwitch(element)</a> ⇒ <code>void</code></dt>
<dd><p>Toggles between &quot;Moon&quot; and &quot;Planet&quot; descriptions for an element and expands a descriptor dropdown.</p>
</dd>
<dt><a href="#expandDescriptor">expandDescriptor(element, planetClass)</a> ⇒ <code>void</code></dt>
<dd><p>Expand a descriptor from a user input and use it to build output for a specified element.</p>
</dd>
<dt><a href="#merchantUpgrades">merchantUpgrades(group)</a> ⇒ <code>void</code></dt>
<dd><p>Generates a list of upgrades for Space Station Merchants.</p>
</dd>
<dt><a href="#addTradeableSections">addTradeableSections()</a></dt>
<dd><p>This function defines commonly used elements and variables, assigns functions to certain input elements, and adds new tradeable input and output sections to the appropriate elements in the trade terminal. It also disables the &quot;Add Tradeable&quot; button if the number of sections would exceed 5.</p>
</dd>
<dt><a href="#enableTradeableAdd">enableTradeableAdd()</a> ⇒ <code>void</code></dt>
<dd><p>Enables the &quot;add tradeable&quot; button in the terminal input section.</p>
</dd>
<dt><a href="#regionLong">regionLong()</a> ⇒ <code>void</code></dt>
<dd><p>Sets the text content of the &#39;regionLong&#39; element to the full name of the region
or a modified version of the name if it contains more than one word.</p>
</dd>
<dt><a href="#addResource">addResource(element)</a> ⇒ <code>undefined</code></dt>
<dd><p>Creates or updates the <code>resources</code> object with a new resource and generates the output to display.</p>
</dd>
<dt><a href="#biomeLinks">biomeLinks(element)</a> ⇒ <code>void</code></dt>
<dd><p>Generates links to biomes based on given element&#39;s value and destination planet number.</p>
</dd>
<dt><a href="#infestedBiomeLinks">infestedBiomeLinks(dest, bool)</a> ⇒ <code>void</code></dt>
<dd><p>Adds or removes links to the infested biome page depending on whether they are checked or not.</p>
</dd>
<dt><a href="#setBiomeText">setBiomeText(array)</a> ⇒ <code>void</code></dt>
<dd><p>Set the text of specified elements with data from an array of values.</p>
</dd>
<dt><a href="#expectedHubTagSentence">expectedHubTagSentence()</a> ⇒ <code>void</code></dt>
<dd><p>Updates the output element to display the expected hub tag for the current system, based on its region and glyphs.</p>
</dd>
<dt><a href="#spaceStationSection">spaceStationSection()</a> ⇒ <code>Object</code></dt>
<dd><p>Creates a section for a space station based on the input data.</p>
</dd>
<dt><a href="#autoBH">autoBH()</a> ⇒ <code>undefined</code></dt>
<dd><p>Autofills the color input with &#39;Black Hole&#39; if the SIV is 79.</p>
</dd>
<dt><a href="#autoPirate">autoPirate(element)</a></dt>
<dd><p>Autofills <code>conflictInput</code> and <code>wealthInput</code> if <code>Pirate</code> is selected on either.</p>
</dd>
<dt><a href="#combineEconConf">combineEconConf()</a> ⇒ <code>void</code></dt>
<dd><p>Autofills conflict/economy/wealth if faction includes &#39;Abandoned&#39; or &#39;Uncharted&#39;</p>
</dd>
<dt><a href="#addTemplate">addTemplate([element])</a></dt>
<dd><p>Adds or removes a template element depending on the checked status of the supplied checkbox.
If no checkbox is supplied, adds element for all system extras checkboxes.</p>
</dd>
<dt><a href="#generateGalleryArray">generateGalleryArray()</a> ⇒ <code>void</code></dt>
<dd><p>Generates an array for the page gallery based on the faction of the current page.
If the faction is &#39;Uncharted&#39; or includes &#39;Abandoned&#39;, the last element is removed.</p>
</dd>
<dt><a href="#searchUpgrades">searchUpgrades(element)</a> ⇒ <code>void</code></dt>
<dd><p>Searches for and highlights checkboxes based on a search term.</p>
</dd>
</dl>

<a name="locationSentence"></a>

## locationSentence()
Generates a sentence that describes the location of the page.

**Kind**: global function  
<a name="locationSentence..output"></a>

### locationSentence~output : <code>string</code>
The sentence describing the location of the page.

**Kind**: inner constant of [<code>locationSentence</code>](#locationSentence)  
<a name="planetInputs"></a>

## planetInputs() ⇒ <code>void</code>
Inserts the planet table into the code.

**Kind**: global function  

* [planetInputs()](#planetInputs) ⇒ <code>void</code>
    * [~clamp(value, min, max)](#planetInputs..clamp) ⇒ <code>number</code>
    * [~diff()](#planetInputs..diff) ⇒ <code>number</code>
    * [~removePlanet()](#planetInputs..removePlanet) ⇒ <code>void</code>
    * [~addPlanet(i)](#planetInputs..addPlanet) ⇒ <code>void</code>

<a name="planetInputs..clamp"></a>

### planetInputs~clamp(value, min, max) ⇒ <code>number</code>
Clamps a value between a minimum and maximum value.

**Kind**: inner method of [<code>planetInputs</code>](#planetInputs)  
**Returns**: <code>number</code> - The clamped value.  

| Param | Type | Description |
| --- | --- | --- |
| value | <code>number</code> | The value to clamp. |
| min | <code>number</code> | The minimum value to clamp to. |
| max | <code>number</code> | The maximum value to clamp to. |

<a name="planetInputs..diff"></a>

### planetInputs~diff() ⇒ <code>number</code>
Calculates the difference between the number of planet sections in the code and the number of planet sections that should exist based on the number of planets and moons.

**Kind**: inner method of [<code>planetInputs</code>](#planetInputs)  
**Returns**: <code>number</code> - The difference in the number of planet sections.  
<a name="planetInputs..removePlanet"></a>

### planetInputs~removePlanet() ⇒ <code>void</code>
Removes a planet section from the planet table.

**Kind**: inner method of [<code>planetInputs</code>](#planetInputs)  
<a name="planetInputs..addPlanet"></a>

### planetInputs~addPlanet(i) ⇒ <code>void</code>
Adds a new planet section to the planet table.

**Kind**: inner method of [<code>planetInputs</code>](#planetInputs)  

| Param | Type | Description |
| --- | --- | --- |
| i | <code>number</code> | The index of the planet section to add. |

<a name="addResourceInput"></a>

## addResourceInput(element, sectionTarget) ⇒ <code>undefined</code>
Adds a new resource input section and updates the global elements list.

**Kind**: global function  
**Returns**: <code>undefined</code> - - Returns nothing.  

| Param | Type | Description |
| --- | --- | --- |
| element | <code>HTMLElement</code> | The HTML element that was clicked. |
| sectionTarget | <code>string</code> | The target section. |

<a name="getResourceInputSections"></a>

## getResourceInputSections(sectionTarget) ⇒ <code>Array.&lt;HTMLElement&gt;</code>
Returns an array of DOM elements that have the attribute "data-resource"
and the attribute "data-planet" that matches the specified "sectionTarget" value.

**Kind**: global function  
**Returns**: <code>Array.&lt;HTMLElement&gt;</code> - - The array of elements that match the specified criteria.  

| Param | Type | Description |
| --- | --- | --- |
| sectionTarget | <code>string</code> | The value to match the "data-planet" attribute of the elements to be returned. |

<a name="getResourceInputSectionCount"></a>

## getResourceInputSectionCount(inputs) ⇒ <code>number</code>
Returns the count of unique 'resource' input sections in the provided array.

**Kind**: global function  
**Returns**: <code>number</code> - - Count of unique 'resource' input sections.  

| Param | Type | Description |
| --- | --- | --- |
| inputs | <code>Array.&lt;HTMLInputElement&gt;</code> | Array of input elements containing a dataset property with a 'resource' key. |

<a name="removeResource"></a>

## removeResource(resourceID) ⇒ <code>void</code>
Removes a specified resource from the page.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| resourceID | <code>string</code> | The ID of the resource input element to remove. |

<a name="moonSwitch"></a>

## moonSwitch(element) ⇒ <code>void</code>
Toggles between "Moon" and "Planet" descriptions for an element and expands a descriptor dropdown.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| element | <code>HTMLInputElement</code> | The element that was clicked. |

<a name="expandDescriptor"></a>

## expandDescriptor(element, planetClass) ⇒ <code>void</code>
Expand a descriptor from a user input and use it to build output for a specified element.

**Kind**: global function  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| element | <code>HTMLElement</code> |  | The element containing the user input. |
| planetClass | <code>string</code> \| <code>null</code> | <code>null</code> | The class of planet or moon. |

<a name="merchantUpgrades"></a>

## merchantUpgrades(group) ⇒ <code>void</code>
Generates a list of upgrades for Space Station Merchants.

**Kind**: global function  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| group | <code>string</code> \| <code>null</code> | <code>null</code> | The ID of the checkbox group to get upgrades for. If not provided, checks all groups. |

<a name="addTradeableSections"></a>

## addTradeableSections()
This function defines commonly used elements and variables, assigns functions to certain input elements, and adds new tradeable input and output sections to the appropriate elements in the trade terminal. It also disables the "Add Tradeable" button if the number of sections would exceed 5.

**Kind**: global function  
**Example**  
```js
addTradeableSections();
```
<a name="enableTradeableAdd"></a>

## enableTradeableAdd() ⇒ <code>void</code>
Enables the "add tradeable" button in the terminal input section.

**Kind**: global function  
<a name="regionLong"></a>

## regionLong() ⇒ <code>void</code>
Sets the text content of the 'regionLong' element to the full name of the region
or a modified version of the name if it contains more than one word.

**Kind**: global function  
<a name="addResource"></a>

## addResource(element) ⇒ <code>undefined</code>
Creates or updates the `resources` object with a new resource and generates the output to display.

**Kind**: global function  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| element | <code>HTMLInputElement</code> \| <code>null</code> | <code></code> | The input element from which to get the resource and planet data. If null, no new resource is added. |

<a name="biomeLinks"></a>

## biomeLinks(element) ⇒ <code>void</code>
Generates links to biomes based on given element's value and destination planet number.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| element | <code>HTMLElement</code> | The HTML element that triggered the function. |

<a name="infestedBiomeLinks"></a>

## infestedBiomeLinks(dest, bool) ⇒ <code>void</code>
Adds or removes links to the infested biome page depending on whether they are checked or not.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| dest | <code>string</code> | The name of the destination of the link. |
| bool | <code>boolean</code> | Whether the link is checked or not. |

<a name="setBiomeText"></a>

## setBiomeText(array) ⇒ <code>void</code>
Set the text of specified elements with data from an array of values.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| array | <code>Array</code> | An array of values to use for setting the text. |

<a name="expectedHubTagSentence"></a>

## expectedHubTagSentence() ⇒ <code>void</code>
Updates the output element to display the expected hub tag for the current system, based on its region and glyphs.

**Kind**: global function  
<a name="spaceStationSection"></a>

## spaceStationSection() ⇒ <code>Object</code>
Creates a section for a space station based on the input data.

**Kind**: global function  
**Returns**: <code>Object</code> - An object containing the structure and faction of the section.  
**Example**  
```js
const section = spaceStationSection();
// section = {
//     structure: ['img', 'note', 'terminal'],
//     faction: 'abandoned'
// }
```
<a name="spaceStationSection..defaultDisplay"></a>

### spaceStationSection~defaultDisplay(section) ⇒ <code>Boolean</code>
Determines if the default display should be used for a space station section.

**Kind**: inner method of [<code>spaceStationSection</code>](#spaceStationSection)  
**Returns**: <code>Boolean</code> - Returns true if the default display should be used, false otherwise.  

| Param | Type | Description |
| --- | --- | --- |
| section | <code>Object</code> | The space station section HTML element. |

<a name="autoBH"></a>

## autoBH() ⇒ <code>undefined</code>
Autofills the color input with 'Black Hole' if the SIV is 79.

**Kind**: global function  
<a name="autoPirate"></a>

## autoPirate(element)
Autofills `conflictInput` and `wealthInput` if `Pirate` is selected on either.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| element | <code>Element</code> | The element that triggered the function call. |

<a name="combineEconConf"></a>

## combineEconConf() ⇒ <code>void</code>
Autofills conflict/economy/wealth if faction includes 'Abandoned' or 'Uncharted'

**Kind**: global function  
<a name="addTemplate"></a>

## addTemplate([element])
Adds or removes a template element depending on the checked status of the supplied checkbox.
If no checkbox is supplied, adds element for all system extras checkboxes.

**Kind**: global function  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| [element] | <code>HTMLInputElement</code> | <code></code> | The checkbox element to check. |

<a name="generateGalleryArray"></a>

## generateGalleryArray() ⇒ <code>void</code>
Generates an array for the page gallery based on the faction of the current page.
If the faction is 'Uncharted' or includes 'Abandoned', the last element is removed.

**Kind**: global function  
<a name="searchUpgrades"></a>

## searchUpgrades(element) ⇒ <code>void</code>
Searches for and highlights checkboxes based on a search term.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| element | <code>HTMLInputElement</code> | The input element to search with. |

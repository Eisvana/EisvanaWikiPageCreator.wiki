## Functions

<dl>
<dt><a href="#getShipData">getShipData()</a> ⇒ <code><a href="#ShipDataObject">ShipDataObject</a></code></dt>
<dd><p>Function to retrieve the ship data object.</p>
</dd>
<dt><a href="#subtypeDropdown">subtypeDropdown()</a> ⇒ <code>void</code></dt>
<dd><p>Set subtype dropdown options based on selected ship type.</p>
</dd>
<dt><a href="#calcS">calcS()</a> ⇒ <code>undefined</code></dt>
<dd><p>Calculates the spawn chance of an S class ship based on the economy rating and type of the system</p>
</dd>
<dt><a href="#showHideStarshipSelects">showHideStarshipSelects()</a> ⇒ <code>void</code></dt>
<dd><p>Shows and hides section based on other input.</p>
</dd>
<dt><a href="#invDropdown">invDropdown()</a> ⇒ <code>void</code></dt>
<dd><p>Sets the dropdown options for the inventory input based on the page data and ship data.</p>
</dd>
<dt><a href="#calcInv">calcInv()</a> ⇒ <code>void</code></dt>
<dd><p>Calculates inventory size based on type and subtype.</p>
</dd>
<dt><a href="#costSlotCalc">costSlotCalc()</a> ⇒ <code>void</code></dt>
<dd><p>Calculates the cost and slot count required for the current pageData.</p>
</dd>
<dt><a href="#loc">loc()</a> ⇒ <code>string</code></dt>
<dd><p>Constructs a location sentence for a discovered ship.</p>
</dd>
<dt><a href="#capitalDetection">capitalDetection()</a> ⇒ <code>string</code></dt>
<dd><p>Determines whether the discovered ship is a capital ship based on inventory size</p>
</dd>
<dt><a href="#freighterSpawn">freighterSpawn()</a> ⇒ <code>string</code></dt>
<dd><p>Determines the method of freighter spawn</p>
</dd>
<dt><a href="#livingShipSpawn">livingShipSpawn()</a> ⇒ <code>string</code></dt>
<dd><p>Determines the method of living ship spawn</p>
</dd>
<dt><a href="#locText">locText()</a> ⇒ <code>string</code></dt>
<dd><p>Constructs the location sentence based on ship type</p>
</dd>
<dt><a href="#addInfo">addInfo()</a> ⇒ <code>string</code></dt>
<dd><p>Constructs additional information sentence that includes the catalogue and research team</p>
</dd>
<dt><a href="#appearanceDropdowns">appearanceDropdowns()</a> ⇒ <code>void</code></dt>
<dd><p>Adds items to the part dropdowns based on the selected ship type.</p>
</dd>
<dt><a href="#appearanceSentence">appearanceSentence()</a> ⇒ <code>void</code></dt>
<dd><p>Sets the actual appearance sentence of the specified creature, using the information provided in the input fields.</p>
</dd>
<dt><a href="#albumOtherExternal">albumOtherExternal()</a> ⇒ <code>string</code></dt>
<dd><p>Fills economy, race, and coords for the &quot;other&quot; parameter on starship album entries.</p>
</dd>
<dt><a href="#albumLinkGen">albumLinkGen()</a> ⇒ <code>String</code></dt>
<dd><p>Generates a link to a starship catalog based on the properties of the pageData object.</p>
</dd>
<dt><a href="#getCatalog">getCatalog()</a> ⇒ <code>String</code></dt>
<dd><p>Returns the appropriate catalog name based on the properties of the pageData object.</p>
</dd>
<dt><a href="#generateGalleryArray">generateGalleryArray()</a> ⇒ <code>void</code></dt>
<dd><p>Creates an array of gallery images based on the current page data.</p>
</dd>
<dt><a href="#redirectPage">redirectPage()</a> ⇒ <code>boolean</code> | <code>string</code></dt>
<dd><p>Redirects to a new page if the page name contains any Greek letters.</p>
</dd>
</dl>

## Typedefs

<dl>
<dt><a href="#ShipDataObject">ShipDataObject</a> : <code>Object</code></dt>
<dd><p>Object containing data related to different types of ships. The pattern is repeated for all ship types.</p>
</dd>
</dl>

<a name="getShipData"></a>

## getShipData() ⇒ [<code>ShipDataObject</code>](#ShipDataObject)
Function to retrieve the ship data object.

**Kind**: global function  
**Returns**: [<code>ShipDataObject</code>](#ShipDataObject) - Ship data object containing data related to different types of ships.  
<a name="getShipData..defaultSections"></a>

### getShipData~defaultSections : [<code>ShipDataObject</code>](#ShipDataObject)
Ship data object containing data related to different types of ships.

**Kind**: inner constant of [<code>getShipData</code>](#getShipData)  
<a name="subtypeDropdown"></a>

## subtypeDropdown() ⇒ <code>void</code>
Set subtype dropdown options based on selected ship type.

**Kind**: global function  
<a name="calcS"></a>

## calcS() ⇒ <code>undefined</code>
Calculates the spawn chance of an S class ship based on the economy rating and type of the system

**Kind**: global function  
<a name="showHideStarshipSelects"></a>

## showHideStarshipSelects() ⇒ <code>void</code>
Shows and hides section based on other input.

**Kind**: global function  
<a name="invDropdown"></a>

## invDropdown() ⇒ <code>void</code>
Sets the dropdown options for the inventory input based on the page data and ship data.

**Kind**: global function  
<a name="calcInv"></a>

## calcInv() ⇒ <code>void</code>
Calculates inventory size based on type and subtype.

**Kind**: global function  
<a name="costSlotCalc"></a>

## costSlotCalc() ⇒ <code>void</code>
Calculates the cost and slot count required for the current pageData.

**Kind**: global function  
<a name="loc"></a>

## loc() ⇒ <code>string</code>
Constructs a location sentence for a discovered ship.

**Kind**: global function  
**Returns**: <code>string</code> - The completed location sentence.  
<a name="capitalDetection"></a>

## capitalDetection() ⇒ <code>string</code>
Determines whether the discovered ship is a capital ship based on inventory size

**Kind**: global function  
**Returns**: <code>string</code> - If ship is a capital ship, returns the string 'Capital'; otherwise returns undefined.  
<a name="freighterSpawn"></a>

## freighterSpawn() ⇒ <code>string</code>
Determines the method of freighter spawn

**Kind**: global function  
**Returns**: <code>string</code> - Returns a sentence describing the freighter spawn location.  
<a name="livingShipSpawn"></a>

## livingShipSpawn() ⇒ <code>string</code>
Determines the method of living ship spawn

**Kind**: global function  
**Returns**: <code>string</code> - Returns a sentence describing the living ship spawn location and coordinates.  
<a name="locText"></a>

## locText() ⇒ <code>string</code>
Constructs the location sentence based on ship type

**Kind**: global function  
**Returns**: <code>string</code> - Returns the location sentence.  
<a name="addInfo"></a>

## addInfo() ⇒ <code>string</code>
Constructs additional information sentence that includes the catalogue and research team

**Kind**: global function  
**Returns**: <code>string</code> - - The additional information sentence  
<a name="appearanceDropdowns"></a>

## appearanceDropdowns() ⇒ <code>void</code>
Adds items to the part dropdowns based on the selected ship type.

**Kind**: global function  
<a name="appearanceSentence"></a>

## appearanceSentence() ⇒ <code>void</code>
Sets the actual appearance sentence of the specified creature, using the information provided in the input fields.

**Kind**: global function  
<a name="albumOtherExternal"></a>

## albumOtherExternal() ⇒ <code>string</code>
Fills economy, race, and coords for the "other" parameter on starship album entries.

**Kind**: global function  
**Returns**: <code>string</code> - Returns a string that includes the filled-out properties.  
<a name="albumLinkGen"></a>

## albumLinkGen() ⇒ <code>String</code>
Generates a link to a starship catalog based on the properties of the pageData object.

**Kind**: global function  
**Returns**: <code>String</code> - The link to the appropriate starship catalog.  
<a name="getCatalog"></a>

## getCatalog() ⇒ <code>String</code>
Returns the appropriate catalog name based on the properties of the pageData object.

**Kind**: global function  
**Returns**: <code>String</code> - The name of the corresponding starship catalog.  
<a name="generateGalleryArray"></a>

## generateGalleryArray() ⇒ <code>void</code>
Creates an array of gallery images based on the current page data.

**Kind**: global function  
<a name="redirectPage"></a>

## redirectPage() ⇒ <code>boolean</code> \| <code>string</code>
Redirects to a new page if the page name contains any Greek letters.

**Kind**: global function  
**Returns**: <code>boolean</code> \| <code>string</code> - Either false if the page name doesn't contain Greek letters or a string with the name containing Greek letters replaced with their English transliterations.  
<a name="ShipDataObject"></a>

## ShipDataObject : <code>Object</code>
Object containing data related to different types of ships. The pattern is repeated for all ship types.

**Kind**: global typedef  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| Freighter | <code>Object</code> | The data related to Freighter ships. |
| Freighter.cost | <code>Object</code> | The cost of each type of Freighter ship. |
| Freighter.cost.Small | <code>string</code> | The cost range of small Freighter ships. |
| Freighter.cost.Large | <code>string</code> | The cost range of large Freighter ships. |
| Freighter.slots | <code>Object</code> | The number of slots each type of Freighter ship has. |
| Freighter.slots.Small | <code>string</code> | The number of slots of small Freighter ships. |
| Freighter.slots.Large | <code>string</code> | The number of slots of large Freighter ships. |
| Freighter.techslots | <code>Object</code> | The number of tech slots each type of Freighter ship has. |
| Freighter.techslots.Small | <code>string</code> | The number of tech slots of small Freighter ships. |
| Freighter.techslots.Large | <code>string</code> | The number of tech slots of large Freighter ships. |
| Freighter.subtypes | <code>Array.&lt;string&gt;</code> | The different subtypes of Freighter ships. |
| Freighter.secParts | <code>Array.&lt;string&gt;</code> | The different secondary parts for Freighter ships. |
| Freighter.accessories | <code>Array.&lt;string&gt;</code> | The different accessories for Freighter ships. |
| Freighter.miscParts | <code>Array.&lt;string&gt;</code> | The different miscellaneous parts for Freighter ships. |
| Freighter.sections | <code>Object</code> | The different sections of the Freighter ship builder. |
| Freighter.sections.subtypeInput | <code>Array.&lt;string&gt;</code> | Controls the visibility of subtype input. |
| Freighter.sections.exoticInput | <code>Array.&lt;string&gt;</code> | Controls the visibility of exotic input. |
| Freighter.sections.pilotInput | <code>Array.&lt;string&gt;</code> | Controls the visibility of pilot input. |
| Freighter.sections.inventoryInput | <code>Array.&lt;string&gt;</code> | Controls the visibility of inventory input. |
| Freighter.sections.classInput | <code>Array.&lt;string&gt;</code> | Controls the visibility of class input. |
| Freighter.sections.maneuverBInput | <code>Array.&lt;string&gt;</code> | Controls the visibility of maneuverability input. |
| Freighter.sections.damageBInput | <code>Array.&lt;string&gt;</code> | Controls the visibility of damage input. |
| Freighter.sections.shieldBInput | <code>Array.&lt;string&gt;</code> | Controls the visibility of shield input. |
| Freighter.sections.warpBInput | <code>Array.&lt;string&gt;</code> | Controls the visibility of warp input. |
| Freighter.sections.economyInput | <code>Array.&lt;string&gt;</code> | Controls the visibility of economy input. |
| Freighter.sections.planetInput | <code>Array.&lt;string&gt;</code> | Controls the visibility of planet input. |
| Freighter.sections.moonInput | <code>Array.&lt;string&gt;</code> | Controls the visibility of moon input. |
| Freighter.sections.axesInput | <code>Array.&lt;string&gt;</code> | Controls the visibility of axes input. |
| Exotic | <code>Object</code> | The data related to Exotic ships. |
| Solar | <code>Object</code> | The data related to Solar ships. |
| Fighter | <code>Object</code> | The data related to Fighter ships. |
| Explorer | <code>Object</code> | The data related to Explorer ships. |
| Hauler | <code>Object</code> | The data related to Hauler ships. |
| Shuttle | <code>Object</code> | The data related to Shuttle ships. |
| "Living | <code>Object</code> | Ship" - The data related to Living ships. |

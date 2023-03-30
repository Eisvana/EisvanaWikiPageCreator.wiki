## Functions

<dl>
<dt><a href="#planetMoon">planetMoon([moon])</a> ⇒ <code>string</code></dt>
<dd><p>Returns the type of celestial body based on whether a moon is present or not.</p>
</dd>
<dt><a href="#planetMoonSentence">planetMoonSentence([planet], [moon])</a> ⇒ <code>string</code></dt>
<dd><p>Sets the text content of <code>globalElements.output.celestialBody</code> to a sentence
describing the input <code>planet</code> and <code>moon</code>. If <code>globalElements.output.celestialBody</code>
is falsy, returns the description string.</p>
</dd>
<dt><a href="#HubGal">HubGal(civ)</a> ⇒ <code>string</code></dt>
<dd><p>Generates the galaxy part of a location sentence based on the given civilization.</p>
</dd>
<dt><a href="#getHubNumber">getHubNumber(regionName)</a> ⇒ <code>number</code> | <code>string</code></dt>
<dd><p>Returns the region number of a Hub region.</p>
</dd>
<dt><a href="#regNr">regNr(regionName)</a> ⇒ <code>string</code></dt>
<dd><p>Returns the sentence part for the location section including the region number.</p>
</dd>
</dl>

<a name="planetMoon"></a>

## planetMoon([moon]) ⇒ <code>string</code>
Returns the type of celestial body based on whether a moon is present or not.

**Kind**: global function  
**Returns**: <code>string</code> - - A string indicating whether the celestial body is a moon or planet.  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| [moon] | <code>boolean</code> | <code>pageData.moon</code> | A boolean indicating whether a moon is present. |

<a name="planetMoonSentence"></a>

## planetMoonSentence([planet], [moon]) ⇒ <code>string</code>
Sets the text content of `globalElements.output.celestialBody` to a sentence
describing the input `planet` and `moon`. If `globalElements.output.celestialBody`
is falsy, returns the description string.

**Kind**: global function  
**Returns**: <code>string</code> - - The description sentence, or "" if `globalElements.output.celestialBody`
                    is falsy.  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| [planet] | <code>string</code> | <code>&quot;pageData.planet&quot;</code> | The name of the planet to describe. |
| [moon] | <code>string</code> | <code>&quot;pageData.moon&quot;</code> | The name of the moon to describe. |

<a name="HubGal"></a>

## HubGal(civ) ⇒ <code>string</code>
Generates the galaxy part of a location sentence based on the given civilization.

**Kind**: global function  
**Returns**: <code>string</code> - The location sentence for the given civilization.  

| Param | Type | Description |
| --- | --- | --- |
| civ | <code>string</code> | The name of the civilization. |

<a name="getHubNumber"></a>

## getHubNumber(regionName) ⇒ <code>number</code> \| <code>string</code>
Returns the region number of a Hub region.

**Kind**: global function  
**Returns**: <code>number</code> \| <code>string</code> - The region number of the Hub region, or 'Huburb' if the region is in GHub and has an index greater than 10.  

| Param | Type | Description |
| --- | --- | --- |
| regionName | <code>string</code> | The name of the region. |

<a name="regNr"></a>

## regNr(regionName) ⇒ <code>string</code>
Returns the sentence part for the location section including the region number.

**Kind**: global function  
**Returns**: <code>string</code> - - The sentence part for the location section including the region number  

| Param | Type | Description |
| --- | --- | --- |
| regionName | <code>string</code> | The name of the region |

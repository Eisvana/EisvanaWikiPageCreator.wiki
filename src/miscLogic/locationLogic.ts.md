## Functions

<dl>
<dt><a href="#planetMoon">planetMoon([moon])</a> ⇒ <code>string</code></dt>
<dd><p>Returns the type of celestial body based on whether a moon is present or not.</p></dd>
<dt><a href="#planetMoonSentence">planetMoonSentence([planet], [moon])</a> ⇒ <code>string</code></dt>
<dd><p>Sets the text content of <code>globalElements.output.celestialBody</code> to a sentence
describing the input <code>planet</code> and <code>moon</code>. If <code>globalElements.output.celestialBody</code>
is falsy, returns the description string.</p></dd>
<dt><a href="#HubGal">HubGal(civ)</a> ⇒ <code>string</code></dt>
<dd><p>Generates the galaxy part of a location sentence based on the given civilization.</p></dd>
<dt><a href="#getHubNumber">getHubNumber(regionName)</a> ⇒ <code>number</code> | <code>string</code></dt>
<dd><p>Returns the region number of a Hub region.</p></dd>
<dt><a href="#regNr">regNr(regionName)</a> ⇒ <code>string</code></dt>
<dd><p>Returns the sentence part for the location section including the region number.</p></dd>
<dt><a href="#locGalaxy">locGalaxy()</a> ⇒ <code>void</code></dt>
<dd><p>Adds region to location sentence</p></dd>
</dl>

<a name="planetMoon"></a>

## planetMoon([moon]) ⇒ <code>string</code>
<p>Returns the type of celestial body based on whether a moon is present or not.</p>

**Kind**: global function  
**Returns**: <code>string</code> - <ul>
<li>A string indicating whether the celestial body is a moon or planet.</li>
</ul>  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| [moon] | <code>boolean</code> | <code>pageData.moon</code> | <p>A boolean indicating whether a moon is present.</p> |

<a name="planetMoonSentence"></a>

## planetMoonSentence([planet], [moon]) ⇒ <code>string</code>
<p>Sets the text content of <code>globalElements.output.celestialBody</code> to a sentence
describing the input <code>planet</code> and <code>moon</code>. If <code>globalElements.output.celestialBody</code>
is falsy, returns the description string.</p>

**Kind**: global function  
**Returns**: <code>string</code> - <ul>
<li>The description sentence, or &quot;&quot; if <code>globalElements.output.celestialBody</code>
is falsy.</li>
</ul>  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| [planet] | <code>string</code> | <code>&quot;pageData.planet&quot;</code> | <p>The name of the planet to describe.</p> |
| [moon] | <code>string</code> | <code>&quot;pageData.moon&quot;</code> | <p>The name of the moon to describe.</p> |

<a name="HubGal"></a>

## HubGal(civ) ⇒ <code>string</code>
<p>Generates the galaxy part of a location sentence based on the given civilization.</p>

**Kind**: global function  
**Returns**: <code>string</code> - <p>The location sentence for the given civilization.</p>  

| Param | Type | Description |
| --- | --- | --- |
| civ | <code>string</code> | <p>The name of the civilization.</p> |

<a name="getHubNumber"></a>

## getHubNumber(regionName) ⇒ <code>number</code> \| <code>string</code>
<p>Returns the region number of a Hub region.</p>

**Kind**: global function  
**Returns**: <code>number</code> \| <code>string</code> - <p>The region number of the Hub region, or 'Huburb' if the region is in GHub and has an index greater than 10.</p>  

| Param | Type | Description |
| --- | --- | --- |
| regionName | <code>string</code> | <p>The name of the region.</p> |

<a name="regNr"></a>

## regNr(regionName) ⇒ <code>string</code>
<p>Returns the sentence part for the location section including the region number.</p>

**Kind**: global function  
**Returns**: <code>string</code> - <ul>
<li>The sentence part for the location section including the region number</li>
</ul>  

| Param | Type | Description |
| --- | --- | --- |
| regionName | <code>string</code> | <p>The name of the region</p> |

<a name="locGalaxy"></a>

## locGalaxy() ⇒ <code>void</code>
<p>Adds region to location sentence</p>

**Kind**: global function  

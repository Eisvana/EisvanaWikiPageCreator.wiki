## Functions

<dl>
<dt><a href="#plural">plural(number, [dest])</a> ⇒ <code>string</code></dt>
<dd><p>Determines the appropriate verb to use based on the given number, and sends the output to the
specified destination if provided.</p>
</dd>
<dt><a href="#planetDescriptor">planetDescriptor(element)</a> ⇒ <code>void</code></dt>
<dd><p>Updates the descriptor text for a planet element.</p>
</dd>
<dt><a href="#locationSentence">locationSentence()</a> ⇒ <code>string</code></dt>
<dd><p>Constructs a sentence describing the location of the current star system.</p>
</dd>
<dt><a href="#addResource">addResource(element)</a> ⇒ <code>void</code></dt>
<dd><p>Adds a new section for entering a planet resource name.</p>
</dd>
<dt><a href="#enableResourceAdd">enableResourceAdd()</a> ⇒ <code>void</code></dt>
<dd><p>Enables the resource add button and disables the resource remove buttons if there are less than 4 resource input sections.
Also calls the resourceList function to update the list of resources.</p>
</dd>
<dt><a href="#resourceList">resourceList()</a> ⇒ <code>void</code></dt>
<dd><p>Gets the data of the resources and generates a list of resources, including their in-game names and shortcuts.
The generated list is then displayed in the HTML elements for the resource list and the resource bullets.</p>
</dd>
<dt><a href="#sentinelSentence">sentinelSentence()</a> ⇒ <code>void</code></dt>
<dd><p>Generates and assigns a sentence describing [[Sentinel]] activity on this page.</p>
</dd>
<dt><a href="#addFauna">addFauna(element)</a> ⇒ <code>Promise</code></dt>
<dd><p>Adds a new fauna section to the page and updates the output section accordingly.</p>
</dd>
<dt><a href="#addFlora">addFlora(element)</a> ⇒ <code>Promise.&lt;void&gt;</code></dt>
<dd><p>Adds a flora element to the page.</p>
</dd>
<dt><a href="#changeTableEntry">changeTableEntry(element)</a> ⇒ <code>void</code></dt>
<dd><p>Function that handles the change in table entries.</p>
</dd>
</dl>

<a name="plural"></a>

## plural(number, [dest]) ⇒ <code>string</code>
Determines the appropriate verb to use based on the given number, and sends the output to the
specified destination if provided.

**Kind**: global function  
**Returns**: <code>string</code> - Either "is" or "are," depending if the number is singular or plural.  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| number | <code>number</code> |  | The number used to decide which verb to use. |
| [dest] | <code>string</code> | <code>null</code> | An optional destination to send the output of the wikiCode() function to. |

<a name="planetDescriptor"></a>

## planetDescriptor(element) ⇒ <code>void</code>
Updates the descriptor text for a planet element.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| element | <code>HTMLElement</code> | The planet element to add the descriptor to. |

<a name="locationSentence"></a>

## locationSentence() ⇒ <code>string</code>
Constructs a sentence describing the location of the current star system.

**Kind**: global function  
**Returns**: <code>string</code> - - A string describing the location of the current star system.  
<a name="addResource"></a>

## addResource(element) ⇒ <code>void</code>
Adds a new section for entering a planet resource name.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| element | <code>Element</code> | The button element that was clicked to add a new section. |

<a name="enableResourceAdd"></a>

## enableResourceAdd() ⇒ <code>void</code>
Enables the resource add button and disables the resource remove buttons if there are less than 4 resource input sections.
Also calls the resourceList function to update the list of resources.

**Kind**: global function  
<a name="resourceList"></a>

## resourceList() ⇒ <code>void</code>
Gets the data of the resources and generates a list of resources, including their in-game names and shortcuts.
The generated list is then displayed in the HTML elements for the resource list and the resource bullets.

**Kind**: global function  
<a name="sentinelSentence"></a>

## sentinelSentence() ⇒ <code>void</code>
Generates and assigns a sentence describing [[Sentinel]] activity on this page.

**Kind**: global function  
<a name="addFauna"></a>

## addFauna(element) ⇒ <code>Promise</code>
Adds a new fauna section to the page and updates the output section accordingly.

**Kind**: global function  
**Returns**: <code>Promise</code> - A promise that resolves when the fauna section is successfully added.  

| Param | Type | Description |
| --- | --- | --- |
| element | <code>Element</code> | The button element that was clicked to add the fauna section. |

<a name="addFlora"></a>

## addFlora(element) ⇒ <code>Promise.&lt;void&gt;</code>
Adds a flora element to the page.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| element | <code>HTMLElement</code> | The element to add the flora to. |

<a name="changeTableEntry"></a>

## changeTableEntry(element) ⇒ <code>void</code>
Function that handles the change in table entries.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| element | <code>HTMLElement</code> | The HTMLElement that was clicked. |

## Constants

<dl>
<dt><a href="#cachedImages">cachedImages</a> : <code>Set</code></dt>
<dd><p>A Set which holds images that have been previously loaded and cached.</p>
</dd>
</dl>

## Functions

<dl>
<dt><a href="#explanation">explanation(heading, text, img)</a></dt>
<dd><p>Displays an explanation modal with optional text and image.</p>
</dd>
<dt><a href="#addAllTooltips">addAllTooltips([dom])</a> ⇒ <code>void</code></dt>
<dd><p>Adds a tooltip to all HTML elements with the class name &#39;tooltip&#39;</p>
</dd>
</dl>

<a name="cachedImages"></a>

## cachedImages : <code>Set</code>
A Set which holds images that have been previously loaded and cached.

**Kind**: global constant  
<a name="explanation"></a>

## explanation(heading, text, img)
Displays an explanation modal with optional text and image.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| heading | <code>string</code> | The heading of the modal. |
| text | <code>string</code> | The text content of the modal. |
| img | <code>string</code> | The URL of the image to display in the modal. |

<a name="addAllTooltips"></a>

## addAllTooltips([dom]) ⇒ <code>void</code>
Adds a tooltip to all HTML elements with the class name 'tooltip'

**Kind**: global function  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| [dom] | <code>Object</code> | <code>document</code> | Optional DOM object to query for elements |

<a name="addAllTooltips..constructTooltip"></a>

### addAllTooltips~constructTooltip(element) ⇒ <code>void</code>
Turns HTML tooltip data into actual interactive tooltip

**Kind**: inner method of [<code>addAllTooltips</code>](#addAllTooltips)  

| Param | Type | Description |
| --- | --- | --- |
| element | <code>Element</code> | The tooltip element to be constructed |

## Constants

<dl>
<dt><a href="#code_template">code_template</a> : <code>string</code></dt>
<dd><p>Adds a section to the input and code.</p></dd>
</dl>

## Functions

<dl>
<dt><a href="#fixHC">fixHC(element)</a> ⇒ <code>void</code></dt>
<dd><p>Replaces HubCoin with the HubCoin link macro</p></dd>
<dt><a href="#showContentImg">showContentImg(element)</a> ⇒ <code>void</code></dt>
<dd><p>Hides or shows an image based on the value of its corresponding checkbox.</p></dd>
<dt><a href="#resetExternal">resetExternal()</a> ⇒ <code>void</code></dt>
<dd><p>Resets the 'contents' element of the global 'output' object to an empty string
and removes all content sections from the page.</p></dd>
</dl>

<a name="code_template"></a>

## code\_template : <code>string</code>
<p>Adds a section to the input and code.</p>

**Kind**: global constant  

| Param | Type | Description |
| --- | --- | --- |
| inputSection | <code>Element</code> | <p>The section to add to the input.</p> |
| outputSection | <code>Element</code> | <p>The section to add to the output.</p> |
| elementList | <code>NodeList</code> | <p>The list of elements with section data.</p> |
| childIndex | <code>number</code> | <p>The index of the child.</p> |
| heading | <code>string</code> | <p>The heading element ID.</p> |
| img | <code>string</code> | <p>The image element ID.</p> |
| text | <code>string</code> | <p>The text element ID.</p> |
| heading_input | <code>string</code> | <p>The heading input element ID.</p> |
| img_input | <code>string</code> | <p>The image input element ID.</p> |
| img_upload | <code>string</code> | <p>The image upload element ID.</p> |
| text_input | <code>string</code> | <p>The text input element ID.</p> |

<a name="fixHC"></a>

## fixHC(element) ⇒ <code>void</code>
<p>Replaces HubCoin with the HubCoin link macro</p>

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| element | <code>HTMLElement</code> | <p>The element to replace HubCoin with HubCoin link macro</p> |

<a name="showContentImg"></a>

## showContentImg(element) ⇒ <code>void</code>
<p>Hides or shows an image based on the value of its corresponding checkbox.</p>

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| element | <code>HTMLElement</code> | <p>The checkbox input element.</p> |

<a name="resetExternal"></a>

## resetExternal() ⇒ <code>void</code>
<p>Resets the 'contents' element of the global 'output' object to an empty string
and removes all content sections from the page.</p>

**Kind**: global function  

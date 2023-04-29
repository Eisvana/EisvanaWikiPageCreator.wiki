## Constants

<dl>
<dt><a href="#code_template">code_template</a> : <code>string</code></dt>
<dd><p>Adds a section to the input and code.</p>
</dd>
</dl>

## Functions

<dl>
<dt><a href="#fixHC">fixHC(element)</a> ⇒ <code>void</code></dt>
<dd><p>Replaces HubCoin with the HubCoin link macro</p>
</dd>
<dt><a href="#showContentImg">showContentImg(element)</a> ⇒ <code>void</code></dt>
<dd><p>Hides or shows an image based on the value of its corresponding checkbox.</p>
</dd>
<dt><a href="#resetExternal">resetExternal()</a> ⇒ <code>void</code></dt>
<dd><p>Resets the &#39;contents&#39; element of the global &#39;output&#39; object to an empty string
and removes all content sections from the page.</p>
</dd>
</dl>

<a name="code_template"></a>

## code\_template : <code>string</code>
Adds a section to the input and code.

**Kind**: global constant  

| Param | Type | Description |
| --- | --- | --- |
| inputSection | <code>Element</code> | The section to add to the input. |
| outputSection | <code>Element</code> | The section to add to the output. |
| elementList | <code>NodeList</code> | The list of elements with section data. |
| childIndex | <code>number</code> | The index of the child. |
| heading | <code>string</code> | The heading element ID. |
| img | <code>string</code> | The image element ID. |
| text | <code>string</code> | The text element ID. |
| heading_input | <code>string</code> | The heading input element ID. |
| img_input | <code>string</code> | The image input element ID. |
| img_upload | <code>string</code> | The image upload element ID. |
| text_input | <code>string</code> | The text input element ID. |

<a name="fixHC"></a>

## fixHC(element) ⇒ <code>void</code>
Replaces HubCoin with the HubCoin link macro

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| element | <code>HTMLElement</code> | The element to replace HubCoin with HubCoin link macro |

<a name="showContentImg"></a>

## showContentImg(element) ⇒ <code>void</code>
Hides or shows an image based on the value of its corresponding checkbox.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| element | <code>HTMLElement</code> | The checkbox input element. |

<a name="resetExternal"></a>

## resetExternal() ⇒ <code>void</code>
Resets the 'contents' element of the global 'output' object to an empty string
and removes all content sections from the page.

**Kind**: global function  

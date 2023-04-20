## Functions

<dl>
<dt><a href="#reset">reset()</a> ⇒ <code>void</code></dt>
<dd><p>Resets all fields in the input form to their default values and clears any outputs.</p>
</dd>
<dt><a href="#copyCode">copyCode(input, wikiCodeId)</a></dt>
<dd><p>Copies the code from the specified input element to the clipboard.</p>
</dd>
<dt><a href="#downloadFile">downloadFile(button)</a> ⇒ <code>void</code></dt>
<dd><p>Downloads a file with the name of the current page and content of globalElements.output.fullArticle.</p>
</dd>
<dt><a href="#createPage">createPage(element, [pagename])</a> ⇒ <code>void</code></dt>
<dd><p>Disables pointer events on the given element, gets the name of the page,
creates a wiki link, and assigns the link to the element.</p>
</dd>
<dt><a href="#assignLink">assignLink(element, link)</a> ⇒ <code>undefined</code></dt>
<dd><p>Assigns the given <code>link</code> to the provided <code>element</code>. Before assigning,
checks if <code>dataIntegrity</code> is valid. If <code>dataIntegrity</code> is invalid,
disables <code>element</code> and displays an error message. Otherwise, assigns
the link to <code>element</code> and opens it in a new tab.</p>
</dd>
<dt><a href="#toggleRedirect">toggleRedirect()</a></dt>
<dd><p>Toggles the display of copy and create redirect buttons.</p>
</dd>
</dl>

<a name="reset"></a>

## reset() ⇒ <code>void</code>
Resets all fields in the input form to their default values and clears any outputs.

**Kind**: global function  
<a name="copyCode"></a>

## copyCode(input, wikiCodeId)
Copies the code from the specified input element to the clipboard.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| input | <code>HTMLElement</code> | The input element containing the code to be copied. |
| wikiCodeId | <code>string</code> | The ID of the wiki code container element. |

<a name="downloadFile"></a>

## downloadFile(button) ⇒ <code>void</code>
Downloads a file with the name of the current page and content of globalElements.output.fullArticle.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| button | <code>HTMLAnchorElement</code> | The anchor element that initiates the file download. |

<a name="createPage"></a>

## createPage(element, [pagename]) ⇒ <code>void</code>
Disables pointer events on the given element, gets the name of the page,
creates a wiki link, and assigns the link to the element.

**Kind**: global function  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| element | <code>HTMLElement</code> |  | The element that the link should be assigned to. |
| [pagename] | <code>string</code> | <code>&quot;pageData.name&quot;</code> | The name of the new wiki page. Defaults to the name specified in the pageData object. |

<a name="assignLink"></a>

## assignLink(element, link) ⇒ <code>undefined</code>
Assigns the given `link` to the provided `element`. Before assigning,
checks if `dataIntegrity` is valid. If `dataIntegrity` is invalid,
disables `element` and displays an error message. Otherwise, assigns
the link to `element` and opens it in a new tab.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| element | <code>Object</code> | The HTML element to assign the link to. |
| link | <code>string</code> | The link to assign to `element`. |

**Example**  
```js
assignLink(myAnchorElement, 'https://www.example.com')
```
<a name="toggleRedirect"></a>

## toggleRedirect()
Toggles the display of copy and create redirect buttons.

**Kind**: global function  

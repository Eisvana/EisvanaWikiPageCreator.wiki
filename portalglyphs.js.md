## Functions

<dl>
<dt><a href="#addPortalGlyphButtons">addPortalGlyphButtons(element, glyphInputBindId)</a> ⇒ <code>void</code></dt>
<dd><p>Adds portal glyph buttons to a specified element.</p>
</dd>
<dt><a href="#executeOnInput">executeOnInput(input)</a></dt>
<dd><p>Calls the <code>oninput</code> function of the input element.</p>
</dd>
<dt><a href="#glyphOnClick">glyphOnClick(button)</a> ⇒ <code>void</code></dt>
<dd><p>Handles the onclick event of a glyph button.</p>
</dd>
<dt><a href="#displayGlyphs">displayGlyphs()</a> ⇒ <code>void</code></dt>
<dd><p>Displays the portal glyphs based on the user&#39;s input, and also updates the wiki code and glyph region on the page.</p>
</dd>
<dt><a href="#deleteCharacter">deleteCharacter(button)</a> ⇒ <code>void</code></dt>
<dd><p>Removes the last character from a given input field, updates the value of the field, and executes <code>executeOnInput</code> with the updated input field.</p>
</dd>
<dt><a href="#glyphInputOnChange">glyphInputOnChange(input)</a> ⇒ <code>void</code></dt>
<dd><p>This function handles the <code>oninput</code> event for the input field for glyph values.</p>
</dd>
<dt><a href="#validateGlyphInput">validateGlyphInput(glyphString)</a> ⇒ <code>string</code></dt>
<dd><p>This function validates a string of portal glyphs by filtering out invalid characters and truncating the result to 12 characters or less.</p>
</dd>
<dt><a href="#validateGlyphs">validateGlyphs(glyphs, [civShort], [regionObj])</a> ⇒ <code>Object</code> | <code>string</code></dt>
<dd><p>This function validates a string of glyphs and returns the region object.</p>
</dd>
<dt><a href="#glyphRegion">glyphRegion(glyphs)</a> ⇒ <code>string</code></dt>
<dd><p>Validates whether a set of glyphs is a valid region and outputs the corresponding Wiki code for it.</p>
</dd>
<dt><a href="#glyphError">glyphError(region, glyphElement)</a> ⇒ <code>void</code></dt>
<dd><p>Displays an error message for a glyph element with an optional invalid region message.</p>
</dd>
<dt><a href="#glyphs2Coords">glyphs2Coords(glyphs)</a> ⇒ <code>string</code></dt>
<dd><p>Converts a glyph string to coordinates.</p>
</dd>
</dl>

<a name="addPortalGlyphButtons"></a>

## addPortalGlyphButtons(element, glyphInputBindId) ⇒ <code>void</code>
Adds portal glyph buttons to a specified element.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| element | <code>HTMLElement</code> | The element to which the buttons should be added. |
| glyphInputBindId | <code>string</code> | The input binding ID for the glyph press function. |

<a name="executeOnInput"></a>

## executeOnInput(input)
Calls the `oninput` function of the input element.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| input | <code>HTMLInputElement</code> | The input element to be executed on. |

<a name="glyphOnClick"></a>

## glyphOnClick(button) ⇒ <code>void</code>
Handles the onclick event of a glyph button.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| button | <code>HTMLButtonElement</code> | The button that was clicked |

<a name="displayGlyphs"></a>

## displayGlyphs() ⇒ <code>void</code>
Displays the portal glyphs based on the user's input, and also updates the wiki code and glyph region on the page.

**Kind**: global function  
<a name="deleteCharacter"></a>

## deleteCharacter(button) ⇒ <code>void</code>
Removes the last character from a given input field, updates the value of the field, and executes `executeOnInput` with the updated input field.

**Kind**: global function  
**Returns**: <code>void</code> - - This function does not return a value.  

| Param | Type | Description |
| --- | --- | --- |
| button | <code>HTMLElement</code> | The button element clicked to invoke this function. |

<a name="glyphInputOnChange"></a>

## glyphInputOnChange(input) ⇒ <code>void</code>
This function handles the `oninput` event for the input field for glyph values.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| input | <code>HTMLInputElement</code> | The input field element for glyph values |

<a name="validateGlyphInput"></a>

## validateGlyphInput(glyphString) ⇒ <code>string</code>
This function validates a string of portal glyphs by filtering out invalid characters and truncating the result to 12 characters or less.

**Kind**: global function  
**Returns**: <code>string</code> - The validated string of portal glyphs  

| Param | Type | Description |
| --- | --- | --- |
| glyphString | <code>string</code> | The string of portal glyphs to validate |

<a name="validateGlyphs"></a>

## validateGlyphs(glyphs, [civShort], [regionObj]) ⇒ <code>Object</code> \| <code>string</code>
This function validates a string of glyphs and returns the region object.

**Kind**: global function  
**Returns**: <code>Object</code> \| <code>string</code> - - The region object or an empty string if the input does not contain 12 glyphs  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| glyphs | <code>string</code> |  | The string of glyphs to validate |
| [civShort] | <code>string</code> | <code>&quot;pageData.civShort&quot;</code> | The short name of the civilization |
| [regionObj] | <code>Object</code> | <code>regions</code> | The object containing the region data |

<a name="glyphRegion"></a>

## glyphRegion(glyphs) ⇒ <code>string</code>
Validates whether a set of glyphs is a valid region and outputs the corresponding Wiki code for it.

**Kind**: global function  
**Returns**: <code>string</code> - The corresponding Wiki code for the valid region, or an empty string if the region is invalid.  

| Param | Type | Description |
| --- | --- | --- |
| glyphs | <code>Array.&lt;string&gt;</code> | An array of Portal Glyph strings. |

<a name="glyphError"></a>

## glyphError(region, glyphElement) ⇒ <code>void</code>
Displays an error message for a glyph element with an optional invalid region message.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| region | <code>string</code> | The region to validate. If undefined, the error message will display a link to a list of valid regions. |
| glyphElement | <code>HTMLElement</code> | The HTML element representing the incorrect glyph. |

<a name="glyphs2Coords"></a>

## glyphs2Coords(glyphs) ⇒ <code>string</code>
Converts a glyph string to coordinates.

**Kind**: global function  
**Returns**: <code>string</code> - A string of coordinates in the format "XXXX:YYYY:ZZZZ:SSSS".  

| Param | Type | Description |
| --- | --- | --- |
| glyphs | <code>string</code> | A string of glyphs representing coordinates. |

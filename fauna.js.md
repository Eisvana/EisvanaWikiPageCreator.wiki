## Functions

<dl>
<dt><a href="#genusDropdown">genusDropdown()</a> ⇒ <code>void</code></dt>
<dd><p>Sets the genus dropdown based on creature data and current ecosystem.</p>
</dd>
<dt><a href="#albumDropdown">albumDropdown()</a> ⇒ <code>void</code></dt>
<dd><p>Generates dropdowns for album names</p>
</dd>
<dt><a href="#addInfo">addInfo()</a> ⇒ <code>void</code></dt>
<dd><p>Generates an additional information sentence based on selected criteria and displays it in a specified HTML element.</p>
</dd>
<dt><a href="#pageName">pageName()</a> ⇒ <code>string</code></dt>
<dd><p>Generates a name to use for a wikilink.</p>
</dd>
<dt><a href="#genusProduces">genusProduces()</a></dt>
<dd><p>Populates the &#39;Produces&#39; dropdown or text field based on the current genus and ecosystem.</p>
</dd>
<dt><a href="#hideSecGenderProps">hideSecGenderProps()</a> ⇒ <code>void</code></dt>
<dd><p>Hides the weight and height of the second gender if none is given or if it is equal to the first gender.</p>
</dd>
<dt><a href="#specialNotes">specialNotes()</a> ⇒ <code>void</code></dt>
<dd><p>Syncs the <code>notes</code> value to the discovery menu notes input or makes it visible for certain keywords.</p>
</dd>
<dt><a href="#specialNotesTextFunc">specialNotesTextFunc()</a> ⇒ <code>void</code></dt>
<dd><p>Handles additional observations that don&#39;t have the additional observations text.</p>
</dd>
<dt><a href="#hideCreaturePrio">hideCreaturePrio()</a></dt>
<dd><p>Shows or hides the creature priority radio buttons.</p>
</dd>
<dt><a href="#creaturePrio">creaturePrio()</a> ⇒ <code>string</code></dt>
<dd><p>Returns the selected value from the &#39;creature priority&#39; radio buttons.</p>
</dd>
<dt><a href="#genderProps">genderProps(property1Name, property2Name)</a> ⇒ <code>void</code></dt>
<dd><p>Provides creature height and weight formatting.</p>
</dd>
<dt><a href="#bundlePropFunctions">bundlePropFunctions()</a> ⇒ <code>void</code></dt>
<dd><p>Bundles property functions for gender, height, and weight.</p>
</dd>
<dt><a href="#hideAlbumEntry">hideAlbumEntry()</a> ⇒ <code>void</code></dt>
<dd><p>Hides the album entry code and album actions buttons if <code>pageData.catalogue</code> is falsy,
or shows them otherwise.</p>
</dd>
<dt><a href="#albumOtherExternal">albumOtherExternal()</a> ⇒ <code>string</code></dt>
<dd><p>This function puts the primary height of an album into the album entry.</p>
</dd>
<dt><a href="#noLineBreak">noLineBreak()</a></dt>
<dd><p>Replaces line breaks in an input element&#39;s value with a single space.
Then passes it to wikiCode function to generate wiki code.</p>
</dd>
<dt><a href="#generateGalleryArray">generateGalleryArray()</a> ⇒ <code>Array.&lt;String&gt;</code></dt>
<dd><p>Generates an array of strings representing the different pages in the gallery.
If pageData.gender2 is defined, the function sets the genders according to the creaturePrio() system.</p>
</dd>
<dt><a href="#redirectPage">redirectPage()</a> ⇒ <code>string</code> | <code>undefined</code></dt>
<dd><p>Gives the pagename of the redirect if it is not equal the real pagename.</p>
</dd>
</dl>

<a name="genusDropdown"></a>

## genusDropdown() ⇒ <code>void</code>
Sets the genus dropdown based on creature data and current ecosystem.

**Kind**: global function  
<a name="albumDropdown"></a>

## albumDropdown() ⇒ <code>void</code>
Generates dropdowns for album names

**Kind**: global function  
<a name="addInfo"></a>

## addInfo() ⇒ <code>void</code>
Generates an additional information sentence based on selected criteria and displays it in a specified HTML element.

**Kind**: global function  
<a name="pageName"></a>

## pageName() ⇒ <code>string</code>
Generates a name to use for a wikilink.

**Kind**: global function  
**Returns**: <code>string</code> - - The name generated for the wikilink.  
<a name="genusProduces"></a>

## genusProduces()
Populates the 'Produces' dropdown or text field based on the current genus and ecosystem.

**Kind**: global function  
<a name="hideSecGenderProps"></a>

## hideSecGenderProps() ⇒ <code>void</code>
Hides the weight and height of the second gender if none is given or if it is equal to the first gender.

**Kind**: global function  
<a name="specialNotes"></a>

## specialNotes() ⇒ <code>void</code>
Syncs the `notes` value to the discovery menu notes input or makes it visible for certain keywords.

**Kind**: global function  
**Example**  
```js
// Example usage:
specialNotes();
```
<a name="specialNotesTextFunc"></a>

## specialNotesTextFunc() ⇒ <code>void</code>
Handles additional observations that don't have the additional observations text.

**Kind**: global function  
<a name="hideCreaturePrio"></a>

## hideCreaturePrio()
Shows or hides the creature priority radio buttons.

**Kind**: global function  
<a name="creaturePrio"></a>

## creaturePrio() ⇒ <code>string</code>
Returns the selected value from the 'creature priority' radio buttons.

**Kind**: global function  
**Returns**: <code>string</code> - The value of the checked radio button.  
<a name="genderProps"></a>

## genderProps(property1Name, property2Name) ⇒ <code>void</code>
Provides creature height and weight formatting.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| property1Name | <code>string</code> | The name of the first property to format. |
| property2Name | <code>string</code> | The name of the second property to format. |

<a name="bundlePropFunctions"></a>

## bundlePropFunctions() ⇒ <code>void</code>
Bundles property functions for gender, height, and weight.

**Kind**: global function  
<a name="hideAlbumEntry"></a>

## hideAlbumEntry() ⇒ <code>void</code>
Hides the album entry code and album actions buttons if `pageData.catalogue` is falsy,
or shows them otherwise.

**Kind**: global function  
<a name="albumOtherExternal"></a>

## albumOtherExternal() ⇒ <code>string</code>
This function puts the primary height of an album into the album entry.

**Kind**: global function  
**Returns**: <code>string</code> - Returns the primary height with an "m" appended to it.  
<a name="noLineBreak"></a>

## noLineBreak()
Replaces line breaks in an input element's value with a single space.
Then passes it to wikiCode function to generate wiki code.

**Kind**: global function  
<a name="generateGalleryArray"></a>

## generateGalleryArray() ⇒ <code>Array.&lt;String&gt;</code>
Generates an array of strings representing the different pages in the gallery.
If pageData.gender2 is defined, the function sets the genders according to the creaturePrio() system.

**Kind**: global function  
**Returns**: <code>Array.&lt;String&gt;</code> - An array of strings representing the different pages in the gallery.  
<a name="redirectPage"></a>

## redirectPage() ⇒ <code>string</code> \| <code>undefined</code>
Gives the pagename of the redirect if it is not equal the real pagename.

**Kind**: global function  
**Returns**: <code>string</code> \| <code>undefined</code> - Returns the updated page name if the page has been renamed, otherwise returns undefined.  

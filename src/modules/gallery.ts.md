## Functions

<dl>
<dt><a href="#galleryUpload">galleryUpload()</a></dt>
<dd><p>Handles gallery image uploads</p></dd>
<dt><a href="#galleryDesc">galleryDesc(dropdownElement, inputId, codeId)</a></dt>
<dd><p>Takes the selected description from a dropdown element and inserts it into an input field.</p></dd>
<dt><a href="#galleryInput">galleryInput(input, galleryId)</a> ⇒ <code>void</code></dt>
<dd><p>Adds or removes descriptions from the gallery.</p></dd>
<dt><a href="#rmGallery">rmGallery(galleryNode, wikiCodeGalleryId)</a></dt>
<dd><p>Removes a gallery entry when the X button is clicked.</p></dd>
<dt><a href="#moveItem">moveItem(evt)</a></dt>
<dd><p>This function moves the selected item in the gallery up or down depending on the drag direction and updates the gallery wikicode accordingly.</p></dd>
<dt><a href="#mobileMoveItem">mobileMoveItem(element, codeId, direction)</a> ⇒ <code>void</code></dt>
<dd><p>Moves item in gallery and gallery wikicode up or down depending on user input</p></dd>
</dl>

<a name="galleryUpload"></a>

## galleryUpload()
<p>Handles gallery image uploads</p>

**Kind**: global function  
<a name="galleryDesc"></a>

## galleryDesc(dropdownElement, inputId, codeId)
<p>Takes the selected description from a dropdown element and inserts it into an input field.</p>

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| dropdownElement | <code>HTMLInputElement</code> | <p>The dropdown element that contains the descriptions.</p> |
| inputId | <code>string</code> | <p>The ID of the input field to insert the selected description.</p> |
| codeId | <code>string</code> | <p>The ID of the code block to update after inserting the description.</p> |

<a name="galleryInput"></a>

## galleryInput(input, galleryId) ⇒ <code>void</code>
<p>Adds or removes descriptions from the gallery.</p>

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| input | <code>HTMLInputElement</code> | <p>The input element containing the description to add or remove</p> |
| galleryId | <code>string</code> | <p>The ID of the gallery element to modify</p> |

<a name="rmGallery"></a>

## rmGallery(galleryNode, wikiCodeGalleryId)
<p>Removes a gallery entry when the X button is clicked.</p>

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| galleryNode | <code>Node</code> | <p>The gallery node to remove from the DOM.</p> |
| wikiCodeGalleryId | <code>string</code> | <p>The ID of the wiki code gallery node.</p> |

<a name="moveItem"></a>

## moveItem(evt)
<p>This function moves the selected item in the gallery up or down depending on the drag direction and updates the gallery wikicode accordingly.</p>

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| evt | <code>Object</code> | <p>The event object containing information about the item that was moved.</p> |

<a name="mobileMoveItem"></a>

## mobileMoveItem(element, codeId, direction) ⇒ <code>void</code>
<p>Moves item in gallery and gallery wikicode up or down depending on user input</p>

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| element | <code>HTMLElement</code> | <p>The element to move</p> |
| codeId | <code>string</code> | <p>The ID of the gallery code item</p> |
| direction | <code>&#x27;up&#x27;</code> \| <code>&#x27;down&#x27;</code> | <p>The direction to move the element</p> |

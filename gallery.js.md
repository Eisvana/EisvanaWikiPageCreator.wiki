## Functions

<dl>
<dt><a href="#galleryUpload">galleryUpload()</a></dt>
<dd><p>Handles gallery image uploads</p>
</dd>
<dt><a href="#galleryDesc">galleryDesc(dropdownElement, inputId, codeId)</a></dt>
<dd><p>Takes the selected description from a dropdown element and inserts it into an input field.</p>
</dd>
<dt><a href="#galleryInput">galleryInput(input, galleryId)</a> ⇒ <code>void</code></dt>
<dd><p>Adds or removes descriptions from the gallery.</p>
</dd>
<dt><a href="#rmGallery">rmGallery(galleryNode, wikiCodeGalleryId)</a></dt>
<dd><p>Removes a gallery entry when the X button is clicked.</p>
</dd>
<dt><a href="#moveItem">moveItem(evt)</a></dt>
<dd><p>This function moves the selected item in the gallery up or down depending on the drag direction and updates the gallery wikicode accordingly.</p>
</dd>
<dt><a href="#mobileMoveItem">mobileMoveItem(element, codeId, direction)</a> ⇒ <code>void</code></dt>
<dd><p>Moves item in gallery and gallery wikicode up or down depending on user input</p>
</dd>
</dl>

<a name="galleryUpload"></a>

## galleryUpload()
Handles gallery image uploads

**Kind**: global function  
<a name="galleryDesc"></a>

## galleryDesc(dropdownElement, inputId, codeId)
Takes the selected description from a dropdown element and inserts it into an input field.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| dropdownElement | <code>HTMLInputElement</code> | The dropdown element that contains the descriptions. |
| inputId | <code>string</code> | The ID of the input field to insert the selected description. |
| codeId | <code>string</code> | The ID of the code block to update after inserting the description. |

<a name="galleryInput"></a>

## galleryInput(input, galleryId) ⇒ <code>void</code>
Adds or removes descriptions from the gallery.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| input | <code>HTMLInputElement</code> | The input element containing the description to add or remove |
| galleryId | <code>string</code> | The ID of the gallery element to modify |

<a name="rmGallery"></a>

## rmGallery(galleryNode, wikiCodeGalleryId)
Removes a gallery entry when the X button is clicked.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| galleryNode | <code>Node</code> | The gallery node to remove from the DOM. |
| wikiCodeGalleryId | <code>string</code> | The ID of the wiki code gallery node. |

<a name="moveItem"></a>

## moveItem(evt)
This function moves the selected item in the gallery up or down depending on the drag direction and updates the gallery wikicode accordingly.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| evt | <code>Object</code> | The event object containing information about the item that was moved. |

<a name="mobileMoveItem"></a>

## mobileMoveItem(element, codeId, direction) ⇒ <code>void</code>
Moves item in gallery and gallery wikicode up or down depending on user input

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| element | <code>HTMLElement</code> | The element to move |
| codeId | <code>string</code> | The ID of the gallery code item |
| direction | <code>&#x27;up&#x27;</code> \| <code>&#x27;down&#x27;</code> | The direction to move the element |

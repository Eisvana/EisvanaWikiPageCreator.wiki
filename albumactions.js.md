## Functions

<dl>
<dt><a href="#albumLink">albumLink(element)</a> ⇒ <code>void</code></dt>
<dd><p>Assigns a link to given element based on the album&#39;s PAGENAME.
Expects external &#39;albumLinkGen()&#39; function which returns the PAGENAME of the album.</p>
</dd>
<dt><a href="#albumItemType">albumItemType()</a> ⇒ <code>string</code></dt>
<dd><p>Sets the output value for the album item type (the part directly behind the civ in the heading).</p>
</dd>
<dt><a href="#albumDesc">albumDesc()</a> ⇒ <code>undefined</code></dt>
<dd><p>Updates the album description element on MT pages (after the album macro, used for MT pages).</p>
</dd>
<dt><a href="#albumDiscoverer">albumDiscoverer()</a> ⇒ <code>string</code></dt>
<dd><p>A function that retrieves information about the discoverer of an album.</p>
</dd>
<dt><a href="#albumCiv">albumCiv()</a> ⇒ <code>void</code></dt>
<dd><p>Sets the name of the civilization in the heading.</p>
</dd>
<dt><a href="#albumName">albumName()</a> ⇒ <code>void</code></dt>
<dd><p>Sets the name of the album in the global output element.</p>
</dd>
<dt><a href="#albumOther">albumOther()</a> ⇒ <code>void</code></dt>
<dd><p>Populates the &quot;other&quot; parameter in the album.</p>
</dd>
<dt><a href="#albumType">albumType()</a> ⇒ <code>string</code></dt>
<dd><p>Sets the album type in the heading before the &quot;entry&quot;.</p>
</dd>
<dt><a href="#updateAlbumData">updateAlbumData()</a></dt>
<dd><p>Updates the album data in the UI based on the page data.</p>
</dd>
<dt><a href="#albumFunctions">albumFunctions()</a> ⇒ <code>void</code></dt>
<dd><p>This function contains several sub-functions which are called only when the album is completely loaded. If the album is already loaded, then the sub-functions will execute immediately. If not, the function listens for the &#39;albumLoaded&#39; event to trigger and then executes the sub-functions.</p>
</dd>
<dt><a href="#albumData">albumData()</a> ⇒ <code>void</code></dt>
<dd><p>Calls all functions related to album creation and updating.</p>
</dd>
</dl>

<a name="albumLink"></a>

## albumLink(element) ⇒ <code>void</code>
Assigns a link to given element based on the album's PAGENAME.
Expects external 'albumLinkGen()' function which returns the PAGENAME of the album.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| element | <code>Element</code> | The element to assign the link to. |

<a name="albumItemType"></a>

## albumItemType() ⇒ <code>string</code>
Sets the output value for the album item type (the part directly behind the civ in the heading).

**Kind**: global function  
**Returns**: <code>string</code> - The type of album item.  
<a name="albumDesc"></a>

## albumDesc() ⇒ <code>undefined</code>
Updates the album description element on MT pages (after the album macro, used for MT pages).

**Kind**: global function  
<a name="albumDiscoverer"></a>

## albumDiscoverer() ⇒ <code>string</code>
A function that retrieves information about the discoverer of an album.

**Kind**: global function  
**Returns**: <code>string</code> - - Returns the discoverer of an album, or a link to the wiki page if available.  
**Example**  
```js
// Sample usage
albumDiscoverer();
```
<a name="albumCiv"></a>

## albumCiv() ⇒ <code>void</code>
Sets the name of the civilization in the heading.

**Kind**: global function  
<a name="albumName"></a>

## albumName() ⇒ <code>void</code>
Sets the name of the album in the global output element.

**Kind**: global function  
<a name="albumOther"></a>

## albumOther() ⇒ <code>void</code>
Populates the "other" parameter in the album.

**Kind**: global function  
<a name="albumType"></a>

## albumType() ⇒ <code>string</code>
Sets the album type in the heading before the "entry".

**Kind**: global function  
**Returns**: <code>string</code> - The album type.  
<a name="updateAlbumData"></a>

## updateAlbumData()
Updates the album data in the UI based on the page data.

**Kind**: global function  
<a name="albumFunctions"></a>

## albumFunctions() ⇒ <code>void</code>
This function contains several sub-functions which are called only when the album is completely loaded. If the album is already loaded, then the sub-functions will execute immediately. If not, the function listens for the 'albumLoaded' event to trigger and then executes the sub-functions.

**Kind**: global function  
<a name="albumData"></a>

## albumData() ⇒ <code>void</code>
Calls all functions related to album creation and updating.

**Kind**: global function  

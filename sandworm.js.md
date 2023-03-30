## Functions

<dl>
<dt><a href="#wormName">wormName()</a> ⇒ <code>void</code></dt>
<dd><p>Assigns a dynamic name to the worm, based on the
planet or moon the worm is on.</p>
</dd>
<dt><a href="#autoSpawn">autoSpawn()</a> ⇒ <code>void</code></dt>
<dd><p>Sets the <code>autospawn</code> value according to the user input and updates the <code>globalEelements.output.autoSpawn</code> element to reflect changes.</p>
</dd>
<dt><a href="#catalogue">catalogue()</a> ⇒ <code>void</code></dt>
<dd><p>Adds information to the wikiCode for a specific album after checking the pageData&#39;s civShort value.
             If it&#39;s &quot;GHub&quot;, it will add information to the &quot;GHEC Sandworm Album&quot;.
             If it&#39;s &quot;CalHub&quot;, it will add information to the &quot;CalHub Rare Fauna Album#Sandworm&quot; page.
             If it&#39;s &quot;EisHub&quot;, it will add information to the &quot;EisHub Shaihuluda Album&quot; page.
             Also adds a &quot;documented by GHEC&quot; sentence to the output.</p>
</dd>
<dt><a href="#generateGalleryArray">generateGalleryArray()</a> ⇒ <code>Array</code></dt>
<dd><p>Generates an array of gallery items for the page</p>
</dd>
</dl>

<a name="wormName"></a>

## wormName() ⇒ <code>void</code>
Assigns a dynamic name to the worm, based on the
planet or moon the worm is on.

**Kind**: global function  
<a name="autoSpawn"></a>

## autoSpawn() ⇒ <code>void</code>
Sets the `autospawn` value according to the user input and updates the `globalEelements.output.autoSpawn` element to reflect changes.

**Kind**: global function  
<a name="catalogue"></a>

## catalogue() ⇒ <code>void</code>
Adds information to the wikiCode for a specific album after checking the pageData's civShort value.
             If it's "GHub", it will add information to the "GHEC Sandworm Album".
             If it's "CalHub", it will add information to the "CalHub Rare Fauna Album#Sandworm" page.
             If it's "EisHub", it will add information to the "EisHub Shaihuluda Album" page.
             Also adds a "documented by GHEC" sentence to the output.

**Kind**: global function  
**Returns**: <code>void</code> - No return value.  
<a name="generateGalleryArray"></a>

## generateGalleryArray() ⇒ <code>Array</code>
Generates an array of gallery items for the page

**Kind**: global function  
**Returns**: <code>Array</code> - - An array of gallery items that are unique to the page  

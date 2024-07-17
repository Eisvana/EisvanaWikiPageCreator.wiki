## Functions

<dl>
<dt><a href="#addMoon">addMoon(element)</a> ⇒ <code>void</code></dt>
<dd><p>Add a new section for adding a moon to a planet.</p></dd>
<dt><a href="#enableMoonAdd">enableMoonAdd()</a> ⇒ <code>void</code></dt>
<dd><p>Enables the add button for moonInputs and triggers the moonList function</p></dd>
<dt><a href="#moonList">moonList()</a> ⇒ <code>undefined</code></dt>
<dd><p>Populates the moon list in the output with the current values of the moonInputs.</p></dd>
<dt><a href="#plural">plural(number, [dest])</a> ⇒ <code>string</code></dt>
<dd><p>Determines the appropriate verb to use based on the given number, and sends the output to the
specified destination if provided.</p></dd>
<dt><a href="#moonSentence">moonSentence()</a> ⇒ <code>void</code></dt>
<dd><p>Generates a sentence describing the moons of the current planet.</p></dd>
</dl>

<a name="addMoon"></a>

## addMoon(element) ⇒ <code>void</code>
<p>Add a new section for adding a moon to a planet.</p>

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| element | <code>HTMLElement</code> | <p>The element that triggered the addition of the moon section.</p> |

<a name="enableMoonAdd"></a>

## enableMoonAdd() ⇒ <code>void</code>
<p>Enables the add button for moonInputs and triggers the moonList function</p>

**Kind**: global function  
<a name="moonList"></a>

## moonList() ⇒ <code>undefined</code>
<p>Populates the moon list in the output with the current values of the moonInputs.</p>

**Kind**: global function  
<a name="plural"></a>

## plural(number, [dest]) ⇒ <code>string</code>
<p>Determines the appropriate verb to use based on the given number, and sends the output to the
specified destination if provided.</p>

**Kind**: global function  
**Returns**: <code>string</code> - <p>Either &quot;is&quot; or &quot;are,&quot; depending if the number is singular or plural.</p>  

| Param | Type | Description |
| --- | --- | --- |
| number | <code>number</code> | <p>The number used to decide which verb to use.</p> |
| [dest] | <code>string</code> | <p>An optional destination to send the output of the wikiCode() function to.</p> |

<a name="moonSentence"></a>

## moonSentence() ⇒ <code>void</code>
<p>Generates a sentence describing the moons of the current planet.</p>

**Kind**: global function  
**Returns**: <code>void</code> - <ul>
<li>Sentence describing the planet's moons.</li>
</ul>  

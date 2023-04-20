## Functions

<dl>
<dt><a href="#docByExternal">docByExternal()</a> ⇒ <code>void</code></dt>
<dd><p>Generates discovered section sentences</p>
</dd>
<dt><a href="#wikiCodePercentage">wikiCodePercentage(element)</a></dt>
<dd><p>Add percentage sign to e-sell/buy property data for wikiCode output.</p>
</dd>
<dt><a href="#autoInfested">autoInfested([element])</a> ⇒ <code>Boolean</code></dt>
<dd><p>Determines whether or not the given element is infested, and updates the page accordingly.</p>
</dd>
<dt><a href="#buildDescriptor">buildDescriptor(descriptor, planetClass, filler)</a> ⇒ <code>string</code></dt>
<dd><p>Builds a descriptor for a planet based on its planet class.</p>
</dd>
<dt><a href="#initialiseSectionInputs">initialiseSectionInputs(sectionSelector)</a> ⇒ <code>void</code></dt>
<dd><p>Initialise form input fields.</p>
</dd>
</dl>

<a name="docByExternal"></a>

## docByExternal() ⇒ <code>void</code>
Generates discovered section sentences

**Kind**: global function  

* [docByExternal()](#docByExternal) ⇒ <code>void</code>
    * [~formatDate(date)](#docByExternal..formatDate) ⇒ <code>string</code>
    * [~research()](#docByExternal..research) ⇒ <code>string</code>
    * [~discoverer()](#docByExternal..discoverer) ⇒ <code>string</code>
    * [~explorer()](#docByExternal..explorer) ⇒ <code>string</code>

<a name="docByExternal..formatDate"></a>

### docByExternal~formatDate(date) ⇒ <code>string</code>
Formats a given date to be in the format 'Month Day, Year'

**Kind**: inner method of [<code>docByExternal</code>](#docByExternal)  
**Returns**: <code>string</code> - The formatted date in the format 'Month Day, Year'  

| Param | Type | Description |
| --- | --- | --- |
| date | <code>string</code> | The date to format in the format 'YYYY-MM-DD' |

<a name="docByExternal..research"></a>

### docByExternal~research() ⇒ <code>string</code>
Determines the research chapter sentence to use

**Kind**: inner method of [<code>docByExternal</code>](#docByExternal)  
**Returns**: <code>string</code> - The research chapter sentence to use  
<a name="docByExternal..discoverer"></a>

### docByExternal~discoverer() ⇒ <code>string</code>
Formats the name of the discoverer

**Kind**: inner method of [<code>docByExternal</code>](#docByExternal)  
**Returns**: <code>string</code> - The formatted name of the discoverer  
<a name="docByExternal..explorer"></a>

### docByExternal~explorer() ⇒ <code>string</code>
Formats and generates sections to be used in the explorer string

**Kind**: inner method of [<code>docByExternal</code>](#docByExternal)  
**Returns**: <code>string</code> - The final generated explorer string  
<a name="wikiCodePercentage"></a>

## wikiCodePercentage(element)
Add percentage sign to e-sell/buy property data for wikiCode output.

**Kind**: global function  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| element | <code>HTMLElement</code> \| <code>null</code> | <code></code> | the element to apply percentage formatting to. |

<a name="autoInfested"></a>

## autoInfested([element]) ⇒ <code>Boolean</code>
Determines whether or not the given element is infested, and updates the page accordingly.

**Kind**: global function  
**Returns**: <code>Boolean</code> - - If on a System page, returns true if the element is Infested, false otherwise. If on a Planet/Moon page, updates the output text and pageData object accordingly, and returns nothing.  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| [element] | <code>HTMLElement</code> | <code>globalElements.input.descriptionInput</code> | The element to check for infestation. |

<a name="buildDescriptor"></a>

## buildDescriptor(descriptor, planetClass, filler) ⇒ <code>string</code>
Builds a descriptor for a planet based on its planet class.

**Kind**: global function  
**Returns**: <code>string</code> - The constructed name for the planet.  

| Param | Type | Description |
| --- | --- | --- |
| descriptor | <code>string</code> | The descriptor to be used in the construction of the planet's name. |
| planetClass | <code>string</code> | The classification of the planet, which will be incorporated into the constructed name. |
| filler | <code>string</code> | A string to be added between the planet class and the descriptor for added emphasis in the name. |

<a name="initialiseSectionInputs"></a>

## initialiseSectionInputs(sectionSelector) ⇒ <code>void</code>
Initialise form input fields.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| sectionSelector | <code>string</code> | CSS selector for the input fields to initialise. |

## Members

<dl>
<dt><a href="#uploadShown">uploadShown</a> : <code>boolean</code></dt>
<dd><p>A boolean indicating whether the upload has been shown.</p>
</dd>
</dl>

## Constants

<dl>
<dt><a href="#GHubHuburbRegions">GHubHuburbRegions</a> : <code>Object.&lt;string, string&gt;</code></dt>
<dd><p>A mapping of region codes to region names for huburb regions in the Galactic Hub</p>
</dd>
<dt><a href="#versions">versions</a> : <code>Array.&lt;string&gt;</code></dt>
<dd><p>An array of version names for the game: No Man&#39;s Sky</p>
</dd>
<dt><a href="#vowels">vowels</a> : <code>string</code></dt>
<dd><p>A string containing the vowels &#39;aeiou&#39;.</p>
</dd>
<dt><a href="#wikiLink">wikiLink</a> : <code>string</code></dt>
<dd><p>A string containing the URL for the No Man&#39;s Sky fandom wiki.</p>
</dd>
<dt><a href="#links">links</a> : <code>Object</code></dt>
<dd><p>An object that contains links.</p>
</dd>
<dt><a href="#pageData">pageData</a> : <code>Object</code></dt>
<dd><p>An object that contains page data.</p>
</dd>
<dt><a href="#cachedHTML">cachedHTML</a> : <code>Object</code></dt>
<dd><p>A object that contains cached HTML snippets.</p>
</dd>
<dt><a href="#dataIntegrityObj">dataIntegrityObj</a> : <code>Object</code></dt>
<dd><p>Object used to store the current page data and check for data integrity issues.</p>
</dd>
<dt><a href="#globalElements">globalElements</a> : <code>Object</code></dt>
<dd><p>An object that stores elements that are consistent across pages. It is filled automatically on page load, combined from other objects like commonElements.</p>
</dd>
<dt><a href="#commonElements">commonElements</a> : <code>Object</code></dt>
<dd><p>An object that defines IDs and names for elements that are consistent across multiple pages.</p>
</dd>
<dt><a href="#elementFunctions">elementFunctions</a> : <code>Object</code></dt>
<dd><p>An object containing functions to assign to each input element on the page.
Functions are in the format &#39;functionName(params)&#39; and can be assigned to each input element using <code>assignElementFunctions</code>.</p>
</dd>
</dl>

## Functions

<dl>
<dt><a href="#addHuburbs">addHuburbs(object)</a> ⇒ <code>void</code></dt>
<dd><p>Adds Galactic Hub huburb regions to an object.
GHub has additional ship and MT hunting grounds</p>
</dd>
<dt><a href="#addInputs">addInputs()</a></dt>
<dd><p>Finds all input, select, and text area elements in the current page and adds their IDs to the commonElements list of input IDs.</p>
</dd>
<dt><a href="#addOutputs">addOutputs()</a></dt>
<dd><p>Finds all output elements in the current page and adds their names or IDs (whichever exists) to the commonElements list of output names/IDs.</p>
</dd>
<dt><a href="#updateGlobalElements">updateGlobalElements(object)</a></dt>
<dd><p>Updates global elements with values from an object.</p>
</dd>
<dt><a href="#assignElementFunctions">assignElementFunctions(object)</a></dt>
<dd><p>Assigns element functions to input elements on the page.</p>
</dd>
<dt><a href="#getInputData">getInputData()</a> ⇒ <code>Object</code></dt>
<dd><p>Returns an object containing references to input elements on the page.</p>
</dd>
<dt><a href="#startUp">startUp()</a></dt>
<dd><p>Runs various startup functions when the page loads.</p>
</dd>
<dt><a href="#preloadHTML">preloadHTML()</a> ⇒ <code>void</code></dt>
<dd><p>Preloads HTML files from the <code>cachedHTML</code> object</p>
</dd>
<dt><a href="#versionDropdown">versionDropdown()</a> ⇒ <code>void</code></dt>
<dd><p>Creates a version dropdown menu in the app UI with custom text labels for certain options.</p>
</dd>
<dt><a href="#setDropdownOptions">setDropdownOptions(element, values, [texts])</a> ⇒ <code>undefined</code></dt>
<dd><p>Sets the options in a dropdown element based on an array
of values and corresponding text.</p>
</dd>
<dt><a href="#assignFunction">assignFunction(element, functionName, [listener], [invert])</a></dt>
<dd><p>Assigns a function to an HTML element&#39;s event listener.</p>
</dd>
<dt><a href="#autoShow">autoShow()</a> ⇒ <code>void</code></dt>
<dd><p>Automatically sets up input fields, checkboxes, stores, and datalists with appropriate functions.</p>
</dd>
<dt><a href="#showAll">showAll()</a> ⇒ <code>void</code></dt>
<dd><p>Displays all input fields, checkboxes, dropdowns, and other relevant elements to the webpage.</p>
</dd>
<dt><a href="#wikiCode">wikiCode(element, dest)</a></dt>
<dd><p>Updates a destination element with the sanitized value of a source element&#39;s value or content.</p>
</dd>
<dt><a href="#getDestElements">getDestElements(dest)</a> ⇒ <code>Array</code></dt>
<dd><p>Returns an array of DOM elements with the specified name or ID.</p>
</dd>
<dt><a href="#checkboxWikiCode">checkboxWikiCode(element)</a></dt>
<dd><p>Handles the change event for a checkbox and updates a DOM element&#39;s text and page data accordingly.</p>
</dd>
<dt><a href="#storeData">storeData(element, [key])</a></dt>
<dd><p>Stores the value of a DOM element in the page data object.</p>
</dd>
<dt><a href="#externalLinks">externalLinks()</a> ⇒ <code>void</code></dt>
<dd><p>Adds target and rel attributes to all external links on the page.</p>
</dd>
<dt><a href="#openWikiLinksExternally">openWikiLinksExternally()</a> ⇒ <code>void</code></dt>
<dd><p>Update all wiki links on the page to open in a new tab.</p>
</dd>
<dt><a href="#wikiCodeSimple">wikiCodeSimple(element)</a></dt>
<dd><p>Places a value from an element into an output element. Does not sanitize wikitext. Can also handle one-to-many relationships.</p>
</dd>
<dt><a href="#addStaticPageData">addStaticPageData(key, value)</a></dt>
<dd><p>Adds static page data to the pageData object. This data is read-only and cannot be changed or deleted.</p>
</dd>
<dt><a href="#civ">civ()</a></dt>
<dd><p>Extracts information based on the user&#39;s input about the civilization and saves it as an object.</p>
</dd>
<dt><a href="#updateCiv">updateCiv()</a></dt>
<dd><p>Updates the research team and glyph region based on the current page data.</p>
</dd>
<dt><a href="#sanitiseString">sanitiseString(input)</a> ⇒ <code>string</code></dt>
<dd><p>Sanitizes a given string by removing all non-link wiki markup, and trimming the result.</p>
</dd>
<dt><a href="#image">image(element)</a> ⇒ <code>void</code></dt>
<dd><p>Handles a file input change event, sanitizes the filename, and generates wiki code.
Throws an error if the file size is larger than 10MB.</p>
</dd>
<dt><a href="#toggleSection">toggleSection(sectionName, button, [attributeName])</a></dt>
<dd><p>Toggles the visibility of all elements with a matching <code>data-${attributeName}</code> attribute
based on the given <code>sectionName</code>. If called without arguments, initializes button element <code>data-display${id}</code>
attributes for all buttons with class &#39;sectionToggle&#39;.</p>
</dd>
<dt><a href="#researchTeamDropdown">researchTeamDropdown([inputElement], [civ])</a> ⇒ <code>void</code></dt>
<dd><p>Generates a dropdown for selecting a research team.</p>
</dd>
<dt><a href="#researchTeam">researchTeam()</a> ⇒ <code>void</code></dt>
<dd><p>Adds a &quot;researchteam&quot; value to <code>pageData</code>, and displays it on the page.</p>
<p>If no &quot;researchteam&quot; value is given, this function will add a default value based on the &quot;civilized&quot; value in <code>pageData</code>.</p>
<p>Additionally, this function expands some &quot;civilized&quot; specific &quot;researchteam&quot; values, and updates the displayed value on the page.</p>
</dd>
<dt><a href="#docBy">docBy()</a> ⇒ <code>void</code></dt>
<dd><p>Adds documentation to a page if the documenter is not the same as the discoverer.
If docByExternal is defined, it will call that function instead.</p>
</dd>
<dt><a href="#displayResearch">displayResearch()</a> ⇒ <code>string</code></dt>
<dd><p>Adjusts the researchteam for display in a sentence.</p>
</dd>
<dt><a href="#formatName">formatName(documenter)</a> ⇒ <code>string</code></dt>
<dd><p>Formats a name to conform to wiki standards.
Plain name is italicised, while a linked name has no formatting.</p>
</dd>
<dt><a href="#hideDiscoverer">hideDiscoverer([keepId], [removeId])</a> ⇒ <code>undefined</code></dt>
<dd><p>Hides the discoverer input fields for a set of paired inputs if one input is populated.
If no input IDs are specified, shows all input fields.</p>
</dd>
<dt><a href="#addInfoBullet">addInfoBullet()</a> ⇒ <code>void</code></dt>
<dd><p>Enables bulletpoint content if more than one sentence.</p>
</dd>
<dt><a href="#errorMessage">errorMessage(element, [msg])</a> ⇒ <code>void</code></dt>
<dd><p>Displays an error message for a given input element in a table cell.</p>
</dd>
<dt><a href="#validateCoords">validateCoords([error])</a> ⇒ <code>string</code></dt>
<dd><p>Validates input coordinates in the format &quot;+/-ddd.dd, +/-ddd.dd&quot;. Throws an error message if the input is invalid.</p>
</dd>
<dt><a href="#hideInput">hideInput(element, [displayValue])</a> ⇒ <code>void</code></dt>
<dd><p>Hides an input cell and its label cell.</p>
</dd>
<dt><a href="#enPrefix">enPrefix(text, [dest])</a> ⇒ <code>string</code></dt>
<dd><p>Returns the English article &quot;a&quot; or &quot;an&quot; which should be used before a given word.</p>
</dd>
<dt><a href="#regexMatch">regexMatch(string, regex)</a> ⇒ <code>boolean</code></dt>
<dd><p>Returns true if a string matches a given regular expression.</p>
</dd>
<dt><a href="#docByResearchteam">docByResearchteam(expected)</a> ⇒ <code>string</code></dt>
<dd><p>Returns documentation text for a discovery page based on the research team that documented it.</p>
</dd>
<dt><a href="#shortenGHub">shortenGHub(civ)</a> ⇒ <code>string</code></dt>
<dd><p>Shortens a civilization name if it matches a specific abbreviation.</p>
</dd>
<dt><a href="#numberStats">numberStats(element, [decimals], [outputRaw])</a> ⇒ <code>string</code> | <code>Object</code></dt>
<dd><p>This function calculates the sum, average, minimum, and maximum of a set of numbers, and formats the results for display on a web page. If no arguments are provided, the function will automatically find and calculate the numbers for all elements with the <code>numberStats</code> property.</p>
</dd>
<dt><a href="#numberError">numberError(element, [value], [decimals], [outputRaw])</a> ⇒ <code>string</code> | <code>number</code></dt>
<dd><p>Validates that a given input element contains only numeric characters, and displays an error message if it doesn&#39;t.</p>
</dd>
<dt><a href="#getNumber">getNumber(number, [decimals], [outputRaw])</a> ⇒ <code>string</code> | <code>number</code></dt>
<dd><p>Parses a string containing a number and returns it as a formatted number string or numeric value.</p>
</dd>
<dt><a href="#datalists">datalists(object)</a></dt>
<dd><p>Creates HTML5 datalists with the provided entries and appends them to the <body> tag.</p>
</dd>
<dt><a href="#forceDatalist">forceDatalist(element)</a> ⇒ <code>void</code></dt>
<dd><p>Validates the option selected in a datalist element.</p>
</dd>
<dt><a href="#checkDataIntegrity">checkDataIntegrity([element], [simple])</a> ⇒ <code>string</code> | <code>false</code></dt>
<dd><p>Checks the integrity of the page data and returns an error message if there&#39;s an issue.</p>
</dd>
<dt><a href="#removeNewlines">removeNewlines(text)</a> ⇒ <code>string</code></dt>
<dd><p>Removes all newlines from a given string.</p>
</dd>
<dt><a href="#getSelectedText">getSelectedText(section)</a> ⇒ <code>string</code></dt>
<dd><p>Returns the selected text within a given section of the wiki page, after performing some preprocessing to remove unwanted text.</p>
</dd>
<dt><a href="#enableTextMarking">enableTextMarking()</a> ⇒ <code>void</code></dt>
<dd><p>Enables text marking on the page. If in debug mode, marks all text. Otherwise, marks only text that has errors.</p>
</dd>
<dt><a href="#preventCopy">preventCopy()</a> ⇒ <code>void</code></dt>
<dd><p>Checks data integrity and displays an error message if data is missing or incorrect</p>
</dd>
<dt><a href="#assignDefaultValue">assignDefaultValue(element, [value])</a> ⇒ <code>void</code></dt>
<dd><p>Assigns a default value to an element if it is empty</p>
</dd>
<dt><a href="#removeSection">removeSection(array)</a> ⇒ <code>void</code></dt>
<dd><p>Removes all sections in a given array</p>
</dd>
<dt><a href="#removeSpecificSection">removeSpecificSection(sectionName, [attribute])</a> ⇒ <code>void</code></dt>
<dd><p>Removes a specific section based on its name and an attribute</p>
</dd>
<dt><a href="#hideOrgName">hideOrgName()</a> ⇒ <code>void</code></dt>
<dd><p>Hides the original name in wikicode if not provided</p>
</dd>
<dt><a href="#getChildIndex">getChildIndex(array, data)</a> ⇒ <code>number</code></dt>
<dd><p>Returns the next available child index of an array of objects, based on a given property.</p>
</dd>
<dt><a href="#sortObj">sortObj(obj, [number])</a> ⇒ <code>Object</code></dt>
<dd><p>Sorts an object alphabetically by keys.</p>
</dd>
<dt><a href="#extractNumber">extractNumber(string)</a> ⇒ <code>string</code></dt>
<dd><p>Returns a string containing all the integers in a given string.
This function only works for integers.</p>
</dd>
<dt><a href="#oddEven">oddEven(number)</a> ⇒ <code>string</code></dt>
<dd><p>Returns a string indicating whether a given number is even or odd.</p>
</dd>
<dt><a href="#loadHTML">loadHTML(url, [varObj])</a> ⇒ <code>Promise.&lt;Document&gt;</code></dt>
<dd><p>Load and parse HTML from a given URL and replace specified variables.</p>
</dd>
<dt><a href="#addStar">addStar(element)</a></dt>
<dd><p>Adds a star to the given element by calling the modifyStar function with the &#39;add&#39; parameter.</p>
</dd>
<dt><a href="#removeStar">removeStar(element)</a></dt>
<dd><p>Removes a star from the given element by calling the modifyStar function with the &#39;remove&#39; parameter.</p>
</dd>
<dt><a href="#modifyStar">modifyStar(element, operation)</a></dt>
<dd><p>Modifies the required label of a given element by adding or removing a star.</p>
</dd>
<dt><a href="#addStars">addStars(array)</a></dt>
<dd><p>Adds a star to each element in the given array of input names.</p>
</dd>
<dt><a href="#requiredError">requiredError(input)</a> ⇒ <code>Array.&lt;boolean, string&gt;</code></dt>
<dd><p>Highlights the input field with a red background color, and returns an error message indicating that the input is missing.</p>
</dd>
</dl>

## Typedefs

<dl>
<dt><a href="#RegionsObject">RegionsObject</a> : <code>Object</code></dt>
<dd><p>An object representing discovery regions and their associated systems.</p>
</dd>
</dl>

<a name="uploadShown"></a>

## uploadShown : <code>boolean</code>
A boolean indicating whether the upload has been shown.

**Kind**: global variable  
<a name="GHubHuburbRegions"></a>

## GHubHuburbRegions : <code>Object.&lt;string, string&gt;</code>
A mapping of region codes to region names for huburb regions in the Galactic Hub

**Kind**: global constant  
<a name="versions"></a>

## versions : <code>Array.&lt;string&gt;</code>
An array of version names for the game: No Man's Sky

**Kind**: global constant  
<a name="vowels"></a>

## vowels : <code>string</code>
A string containing the vowels 'aeiou'.

**Kind**: global constant  
<a name="wikiLink"></a>

## wikiLink : <code>string</code>
A string containing the URL for the No Man's Sky fandom wiki.

**Kind**: global constant  
<a name="links"></a>

## links : <code>Object</code>
An object that contains links.

**Kind**: global constant  
<a name="pageData"></a>

## pageData : <code>Object</code>
An object that contains page data.

**Kind**: global constant  
<a name="cachedHTML"></a>

## cachedHTML : <code>Object</code>
A object that contains cached HTML snippets.

**Kind**: global constant  
<a name="dataIntegrityObj"></a>

## dataIntegrityObj : <code>Object</code>
Object used to store the current page data and check for data integrity issues.

**Kind**: global constant  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| text | <code>string</code> | The current page data, represented as a string. |
| copy | <code>boolean</code> | Whether the current page's data has been copied. |

<a name="globalElements"></a>

## globalElements : <code>Object</code>
An object that stores elements that are consistent across pages. It is filled automatically on page load, combined from other objects like commonElements.

**Kind**: global constant  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| input | <code>Object</code> | An object that contains input elements. |
| output | <code>Object</code> | An object that contains output elements. |

<a name="commonElements"></a>

## commonElements : <code>Object</code>
An object that defines IDs and names for elements that are consistent across multiple pages.

**Kind**: global constant  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| input | <code>Object</code> | An object that contains input elements. |
| output | <code>Object</code> | An object that contains output elements. |

<a name="elementFunctions"></a>

## elementFunctions : <code>Object</code>
An object containing functions to assign to each input element on the page.
Functions are in the format 'functionName(params)' and can be assigned to each input element using `assignElementFunctions`.

**Kind**: global constant  
<a name="addHuburbs"></a>

## addHuburbs(object) ⇒ <code>void</code>
Adds Galactic Hub huburb regions to an object.
GHub has additional ship and MT hunting grounds

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| object | <code>Object</code> | The object to add Galactic Hub regions to |

<a name="addInputs"></a>

## addInputs()
Finds all input, select, and text area elements in the current page and adds their IDs to the commonElements list of input IDs.

**Kind**: global function  
<a name="addOutputs"></a>

## addOutputs()
Finds all output elements in the current page and adds their names or IDs (whichever exists) to the commonElements list of output names/IDs.

**Kind**: global function  
<a name="updateGlobalElements"></a>

## updateGlobalElements(object)
Updates global elements with values from an object.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| object | <code>Object</code> | The object containing values to be updated. |

<a name="assignElementFunctions"></a>

## assignElementFunctions(object)
Assigns element functions to input elements on the page.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| object | <code>Object</code> | An object where each key corresponds to the ID of an input element on the page, and the value is an array of strings containing functions to assign to that input element. |

<a name="getInputData"></a>

## getInputData() ⇒ <code>Object</code>
Returns an object containing references to input elements on the page.

**Kind**: global function  
**Returns**: <code>Object</code> - An object with properties "inputs", "checkboxes", "stores", "defaults", "simple", and "lists", each containing an array of relevant input elements.  
<a name="startUp"></a>

## startUp()
Runs various startup functions when the page loads.

**Kind**: global function  
<a name="preloadHTML"></a>

## preloadHTML() ⇒ <code>void</code>
Preloads HTML files from the `cachedHTML` object

**Kind**: global function  
<a name="versionDropdown"></a>

## versionDropdown() ⇒ <code>void</code>
Creates a version dropdown menu in the app UI with custom text labels for certain options.

**Kind**: global function  
<a name="setDropdownOptions"></a>

## setDropdownOptions(element, values, [texts]) ⇒ <code>undefined</code>
Sets the options in a dropdown element based on an array
of values and corresponding text.

**Kind**: global function  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| element | <code>HTMLElement</code> |  | The dropdown element to update. |
| values | <code>Array</code> |  | An array of values to use for each option. |
| [texts] | <code>Array</code> | <code>values</code> | An optional array of text to use for each option. If no text is provided, the value will be used instead. |

<a name="assignFunction"></a>

## assignFunction(element, functionName, [listener], [invert])
Assigns a function to an HTML element's event listener.

**Kind**: global function  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| element | <code>HTMLElement</code> |  | The HTML element to assign the function to. |
| functionName | <code>string</code> |  | The name of the function to assign to the event listener. |
| [listener] | <code>function</code> | <code></code> | An optional function that returns the name of the event listener to use. |
| [invert] | <code>boolean</code> | <code>false</code> | An optional boolean indicating whether to invert the order of the function assignment. |

<a name="autoShow"></a>

## autoShow() ⇒ <code>void</code>
Automatically sets up input fields, checkboxes, stores, and datalists with appropriate functions.

**Kind**: global function  
**Returns**: <code>void</code> - Nothing is returned by this function.  
<a name="showAll"></a>

## showAll() ⇒ <code>void</code>
Displays all input fields, checkboxes, dropdowns, and other relevant elements to the webpage.

**Kind**: global function  
<a name="wikiCode"></a>

## wikiCode(element, dest)
Updates a destination element with the sanitized value of a source element's value or content.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| element | <code>Object</code> | The source element to retrieve value or content from. |
| dest | <code>string</code> | The ID of the destination element(s) to update, specified in a data attribute on the source element. |

<a name="getDestElements"></a>

## getDestElements(dest) ⇒ <code>Array</code>
Returns an array of DOM elements with the specified name or ID.

**Kind**: global function  
**Returns**: <code>Array</code> - An array of matching DOM elements.  

| Param | Type | Description |
| --- | --- | --- |
| dest | <code>string</code> | The name or ID of the elements to search for. |

<a name="checkboxWikiCode"></a>

## checkboxWikiCode(element)
Handles the change event for a checkbox and updates a DOM element's text and page data accordingly.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| element | <code>Object</code> | The checkbox element that triggered the event. |

<a name="storeData"></a>

## storeData(element, [key])
Stores the value of a DOM element in the page data object.

**Kind**: global function  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| element | <code>Object</code> |  | The DOM element whose value will be stored. |
| [key] | <code>string</code> | <code>&quot;element.dataset.destNoauto&quot;</code> | The key under which the value will be stored in the page data object. Defaults to the value of the element's `dest-noauto` attribute. |

<a name="externalLinks"></a>

## externalLinks() ⇒ <code>void</code>
Adds target and rel attributes to all external links on the page.

**Kind**: global function  
<a name="openWikiLinksExternally"></a>

## openWikiLinksExternally() ⇒ <code>void</code>
Update all wiki links on the page to open in a new tab.

**Kind**: global function  
<a name="wikiCodeSimple"></a>

## wikiCodeSimple(element)
Places a value from an element into an output element. Does not sanitize wikitext. Can also handle one-to-many relationships.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| element | <code>HTMLElement</code> | The input element to source the value from. |

<a name="addStaticPageData"></a>

## addStaticPageData(key, value)
Adds static page data to the pageData object. This data is read-only and cannot be changed or deleted.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| key | <code>string</code> | The key of the data to add. |
| value | <code>\*</code> | The value of the data to add. |

<a name="civ"></a>

## civ()
Extracts information based on the user's input about the civilization and saves it as an object.

**Kind**: global function  
<a name="updateCiv"></a>

## updateCiv()
Updates the research team and glyph region based on the current page data.

**Kind**: global function  
<a name="sanitiseString"></a>

## sanitiseString(input) ⇒ <code>string</code>
Sanitizes a given string by removing all non-link wiki markup, and trimming the result.

**Kind**: global function  
**Returns**: <code>string</code> - The sanitized string with all non-link wiki markup removed.  

| Param | Type | Description |
| --- | --- | --- |
| input | <code>string</code> | The string to sanitize. Must contain only wiki links, templates, and external links in wiki markup. |

**Example**  
```js
// returns "this [[is]] a test [[with some extra markup mixed in]]crazy[http://test-link.com]link[http://another-link.net]abc[[d]]efghijklmnopqrstuv^w_x[[yz[http://nested-link.com]"
const inputString = "this [[is]] a {test} [[with] some {extra} {markup} {mixed [in}]}]crazy[http://test-link.com]link[http://another-link.net][a][b][c][[d]]e{f}g{hi}jkl[m]nop[qrs]t[u]v^w_x[[y]z{[http://nested-link.com]}";
const outputString = sanitiseString(inputString);
```

* [sanitiseString(input)](#sanitiseString) ⇒ <code>string</code>
    * [~removeSpecificMarkup(string, markup)](#sanitiseString..removeSpecificMarkup) ⇒ <code>string</code>
    * [~skipFirst(string, char)](#sanitiseString..skipFirst) ⇒ <code>string</code>

<a name="sanitiseString..removeSpecificMarkup"></a>

### sanitiseString~removeSpecificMarkup(string, markup) ⇒ <code>string</code>
Removes all instances of a specific wiki markup character from a given string.

**Kind**: inner method of [<code>sanitiseString</code>](#sanitiseString)  
**Returns**: <code>string</code> - The string with all instances of the markup character removed.  

| Param | Type | Description |
| --- | --- | --- |
| string | <code>string</code> | The string to remove markup from. |
| markup | <code>string</code> | The wiki markup character to remove. |

<a name="sanitiseString..skipFirst"></a>

### sanitiseString~skipFirst(string, char) ⇒ <code>string</code>
Removes the first occurrence of a given character in every occurrence of a double-wiki-markup-separated string.

**Kind**: inner method of [<code>sanitiseString</code>](#sanitiseString)  
**Returns**: <code>string</code> - The modified string with the character removed.  

| Param | Type | Description |
| --- | --- | --- |
| string | <code>string</code> | The string to modify. |
| char | <code>string</code> | The character to remove. |

<a name="image"></a>

## image(element) ⇒ <code>void</code>
Handles a file input change event, sanitizes the filename, and generates wiki code.
Throws an error if the file size is larger than 10MB.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| element | <code>HTMLInputElement</code> | The file input element to process. |

<a name="toggleSection"></a>

## toggleSection(sectionName, button, [attributeName])
Toggles the visibility of all elements with a matching `data-${attributeName}` attribute
based on the given `sectionName`. If called without arguments, initializes button element `data-display${id}`
attributes for all buttons with class 'sectionToggle'.

**Kind**: global function  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| sectionName | <code>string</code> |  | The value of the `data-${attributeName}` attribute to match. |
| button | <code>HTMLElement</code> |  | The button element that triggered the toggle action. |
| [attributeName] | <code>string</code> | <code>&quot;&#x27;section&#x27;&quot;</code> | The name of the data attribute to match against. |

<a name="researchTeamDropdown"></a>

## researchTeamDropdown([inputElement], [civ]) ⇒ <code>void</code>
Generates a dropdown for selecting a research team.

**Kind**: global function  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| [inputElement] | <code>HTMLInputElement</code> | <code>globalElements.input.researchTeam</code> | The input element to generate the dropdown for. |
| [civ] | <code>string</code> | <code>&quot;pageData.civShort&quot;</code> | The civilization to generate the dropdown for. Defaults to the current civilization. |

<a name="researchTeam"></a>

## researchTeam() ⇒ <code>void</code>
Adds a "researchteam" value to `pageData`, and displays it on the page.

If no "researchteam" value is given, this function will add a default value based on the "civilized" value in `pageData`.

Additionally, this function expands some "civilized" specific "researchteam" values, and updates the displayed value on the page.

**Kind**: global function  
<a name="docBy"></a>

## docBy() ⇒ <code>void</code>
Adds documentation to a page if the documenter is not the same as the discoverer.
If docByExternal is defined, it will call that function instead.

**Kind**: global function  
<a name="displayResearch"></a>

## displayResearch() ⇒ <code>string</code>
Adjusts the researchteam for display in a sentence.

**Kind**: global function  
**Returns**: <code>string</code> - Returns a string that describes the research team  
<a name="formatName"></a>

## formatName(documenter) ⇒ <code>string</code>
Formats a name to conform to wiki standards.
Plain name is italicised, while a linked name has no formatting.

**Kind**: global function  
**Returns**: <code>string</code> - - The formatted name.  

| Param | Type | Description |
| --- | --- | --- |
| documenter | <code>string</code> | The name to be formatted. |

<a name="hideDiscoverer"></a>

## hideDiscoverer([keepId], [removeId]) ⇒ <code>undefined</code>
Hides the discoverer input fields for a set of paired inputs if one input is populated.
If no input IDs are specified, shows all input fields.

**Kind**: global function  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| [keepId] | <code>string</code> | <code>null</code> | ID of paired input to keep visible. |
| [removeId] | <code>string</code> | <code>null</code> | ID of paired input to hide. |

<a name="addInfoBullet"></a>

## addInfoBullet() ⇒ <code>void</code>
Enables bulletpoint content if more than one sentence.

**Kind**: global function  
<a name="errorMessage"></a>

## errorMessage(element, [msg]) ⇒ <code>void</code>
Displays an error message for a given input element in a table cell.

**Kind**: global function  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| element | <code>HTMLElement</code> |  | The input element for which to display the error. |
| [msg] | <code>string</code> \| <code>null</code> | <code>null</code> | The error message to display. If null, any existing error message is removed. |

<a name="validateCoords"></a>

## validateCoords([error]) ⇒ <code>string</code>
Validates input coordinates in the format "+/-ddd.dd, +/-ddd.dd". Throws an error message if the input is invalid.

**Kind**: global function  
**Returns**: <code>string</code> - - Returns "error" if the input is invalid, otherwise returns undefined.  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| [error] | <code>Boolean</code> | <code>true</code> | Whether to display an error message if the input is invalid. Defaults to true. |

**Example**  
```js
// The following input would be considered invalid: "12.34, 56.78"
validateCoords();
```
<a name="hideInput"></a>

## hideInput(element, [displayValue]) ⇒ <code>void</code>
Hides an input cell and its label cell.

**Kind**: global function  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| element | <code>HTMLElement</code> |  | The input element to be hidden. |
| [displayValue] | <code>string</code> | <code>null</code> | The CSS display value to apply to the input and label cells. Defaults to an empty string if not specified. |

<a name="enPrefix"></a>

## enPrefix(text, [dest]) ⇒ <code>string</code>
Returns the English article "a" or "an" which should be used before a given word.

**Kind**: global function  
**Returns**: <code>string</code> - The article to use before `text`.  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| text | <code>string</code> |  | The word to prefix with an article. |
| [dest] | <code>string</code> | <code>null</code> | The destination to write the output to using `wikiCode()`. Optional. |

<a name="regexMatch"></a>

## regexMatch(string, regex) ⇒ <code>boolean</code>
Returns true if a string matches a given regular expression.

**Kind**: global function  
**Returns**: <code>boolean</code> - - True if the string matches the regex, false otherwise.  

| Param | Type | Description |
| --- | --- | --- |
| string | <code>string</code> | The string to match. |
| regex | <code>RegExp</code> | The regular expression to match against. |

<a name="docByResearchteam"></a>

## docByResearchteam(expected) ⇒ <code>string</code>
Returns documentation text for a discovery page based on the research team that documented it.

**Kind**: global function  
**Returns**: <code>string</code> - - The documentation text, including the research team name if it matches the expected abbreviation.  

| Param | Type | Description |
| --- | --- | --- |
| expected | <code>string</code> | The expected research team abbreviation (e.g., 'GHSH' or 'GHEC'). |

<a name="shortenGHub"></a>

## shortenGHub(civ) ⇒ <code>string</code>
Shortens a civilization name if it matches a specific abbreviation.

**Kind**: global function  
**Returns**: <code>string</code> - - The shortened civilization name, or the original name if it doesn't match an abbreviation.  

| Param | Type | Description |
| --- | --- | --- |
| civ | <code>string</code> | The civilization name to shorten. |

<a name="numberStats"></a>

## numberStats(element, [decimals], [outputRaw]) ⇒ <code>string</code> \| <code>Object</code>
This function calculates the sum, average, minimum, and maximum of a set of numbers, and formats the results for display on a web page. If no arguments are provided, the function will automatically find and calculate the numbers for all elements with the `numberStats` property.

**Kind**: global function  
**Returns**: <code>string</code> \| <code>Object</code> - The formatted statistics string (and optionally, the raw calculation values).  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| element | <code>HTMLElement</code> |  | The HTML element to calculate statistics for. |
| [decimals] | <code>number</code> | <code></code> | The number of decimal places to use in formatted results. If `null`, the function will use the default number of decimal places. |
| [outputRaw] | <code>boolean</code> | <code>false</code> | Whether to output the raw calculation values along with the formatted results. If `true`, the function will return an object with `formatted` and `raw` properties; if `false`, it will return only the formatted string. |

<a name="numberError"></a>

## numberError(element, [value], [decimals], [outputRaw]) ⇒ <code>string</code> \| <code>number</code>
Validates that a given input element contains only numeric characters, and displays an error message if it doesn't.

**Kind**: global function  
**Returns**: <code>string</code> \| <code>number</code> - - The input value, parsed as a number (if valid) or an empty string (if not valid).  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| element | <code>Element</code> |  | The input element to validate. |
| [value] | <code>string</code> | <code>&quot;element.value&quot;</code> | The value to validate (defaults to the value of the input element). |
| [decimals] | <code>number</code> | <code></code> | The number of decimal places to use when formatting the input value (if outputRaw is false). |
| [outputRaw] | <code>boolean</code> | <code>false</code> | If true, returns the raw input value without formatting. |

<a name="getNumber"></a>

## getNumber(number, [decimals], [outputRaw]) ⇒ <code>string</code> \| <code>number</code>
Parses a string containing a number and returns it as a formatted number string or numeric value.

**Kind**: global function  
**Returns**: <code>string</code> \| <code>number</code> - - The parsed number, formatted with commas and the specified number of decimal places (if decimals is non-null), or the raw parsed value (if outputRaw is true).  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| number | <code>string</code> |  | The string to parse as a number. |
| [decimals] | <code>number</code> | <code></code> | The number of decimal places to use when formatting the output value. |
| [outputRaw] | <code>boolean</code> | <code>false</code> | If true, returns the raw parsed value without formatting. |

<a name="datalists"></a>

## datalists(object)
Creates HTML5 datalists with the provided entries and appends them to the <body> tag.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| object | <code>Object</code> | An object containing datalist IDs as keys with an array of entries as values. |

**Example**  
```js
// Creates a datalist with ID datalist1 and two entries, "entry1" and "entry2"
datalists({datalist1: ["entry1", "entry2"]});
```
<a name="forceDatalist"></a>

## forceDatalist(element) ⇒ <code>void</code>
Validates the option selected in a datalist element.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| element | <code>HTMLInputElement</code> | The input element with the datalist. |

<a name="checkDataIntegrity"></a>

## checkDataIntegrity([element], [simple]) ⇒ <code>string</code> \| <code>false</code>
Checks the integrity of the page data and returns an error message if there's an issue.

**Kind**: global function  
**Returns**: <code>string</code> \| <code>false</code> - A string with an error message if a data integrity issue was found, or false otherwise.  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| [element] | <code>HTMLElement</code> | <code></code> | The HTML element related to the data check. |
| [simple] | <code>boolean</code> | <code>false</code> | Indicates whether to perform a simple data check. |

<a name="removeNewlines"></a>

## removeNewlines(text) ⇒ <code>string</code>
Removes all newlines from a given string.

**Kind**: global function  
**Returns**: <code>string</code> - - A modified string with all newlines replaced by empty spaces.  

| Param | Type | Description |
| --- | --- | --- |
| text | <code>string</code> | The text string to remove newlines from. |

<a name="getSelectedText"></a>

## getSelectedText(section) ⇒ <code>string</code>
Returns the selected text within a given section of the wiki page, after performing some preprocessing to remove unwanted text.

**Kind**: global function  
**Returns**: <code>string</code> - - The selected text as a trimmed string, with any button text removed.  

| Param | Type | Description |
| --- | --- | --- |
| section | <code>Object</code> | The HTML element representing the section to search for selected text. |

<a name="enableTextMarking"></a>

## enableTextMarking() ⇒ <code>void</code>
Enables text marking on the page. If in debug mode, marks all text. Otherwise, marks only text that has errors.

**Kind**: global function  
<a name="preventCopy"></a>

## preventCopy() ⇒ <code>void</code>
Checks data integrity and displays an error message if data is missing or incorrect

**Kind**: global function  
<a name="assignDefaultValue"></a>

## assignDefaultValue(element, [value]) ⇒ <code>void</code>
Assigns a default value to an element if it is empty

**Kind**: global function  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| element | <code>HTMLElement</code> |  | The element to assign a default value to |
| [value] | <code>string</code> | <code>&quot;element.dataset.default&quot;</code> | The default value to assign (if no value is provided, the element's "data-default" attribute will be used) |

<a name="removeSection"></a>

## removeSection(array) ⇒ <code>void</code>
Removes all sections in a given array

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| array | <code>Array.&lt;HTMLElement&gt;</code> | The array of elements to remove |

<a name="removeSpecificSection"></a>

## removeSpecificSection(sectionName, [attribute]) ⇒ <code>void</code>
Removes a specific section based on its name and an attribute

**Kind**: global function  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| sectionName | <code>string</code> |  | The name of the section to remove |
| [attribute] | <code>string</code> | <code>&quot;&#x27;section&#x27;&quot;</code> | The data-attribute to search for (defaults to "section") |

<a name="hideOrgName"></a>

## hideOrgName() ⇒ <code>void</code>
Hides the original name in wikicode if not provided

**Kind**: global function  
<a name="getChildIndex"></a>

## getChildIndex(array, data) ⇒ <code>number</code>
Returns the next available child index of an array of objects, based on a given property.

**Kind**: global function  
**Returns**: <code>number</code> - - The next available child index.  

| Param | Type | Description |
| --- | --- | --- |
| array | <code>Array</code> | The array of objects to check. |
| data | <code>string</code> | The path to the property to check for an index, in dot notation (e.g. 'dataset.planet'). |

<a name="sortObj"></a>

## sortObj(obj, [number]) ⇒ <code>Object</code>
Sorts an object alphabetically by keys.

**Kind**: global function  
**Returns**: <code>Object</code> - - A new object with the same key-value pairs as the input object, but with the keys sorted alphabetically.  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| obj | <code>Object</code> |  | The object to be sorted. |
| [number] | <code>boolean</code> | <code>false</code> | A flag indicating whether numbers should be sorted correctly (i.e. by numerical value) or not (i.e. by string value). Default is false. |

<a name="extractNumber"></a>

## extractNumber(string) ⇒ <code>string</code>
Returns a string containing all the integers in a given string.
This function only works for integers.

**Kind**: global function  
**Returns**: <code>string</code> - A string containing all the integers in the input string.  

| Param | Type | Description |
| --- | --- | --- |
| string | <code>string</code> | The string to extract integers from. |

<a name="oddEven"></a>

## oddEven(number) ⇒ <code>string</code>
Returns a string indicating whether a given number is even or odd.

**Kind**: global function  
**Returns**: <code>string</code> - A string indicating whether the number is 'even' or 'odd'  

| Param | Type | Description |
| --- | --- | --- |
| number | <code>number</code> | The number to check. |

<a name="loadHTML"></a>

## loadHTML(url, [varObj]) ⇒ <code>Promise.&lt;Document&gt;</code>
Load and parse HTML from a given URL and replace specified variables.

**Kind**: global function  
**Returns**: <code>Promise.&lt;Document&gt;</code> - - A promise that resolves with the parsed HTML DOM of the loaded file.
The loaded HTML is cached in the `cachedHTML` object to improve performance on subsequent calls.  

| Param | Type | Description |
| --- | --- | --- |
| url | <code>string</code> | The URL of the HTML file to load. |
| [varObj] | <code>Object</code> | An object containing key-value pairs to replace in the loaded HTML. |

<a name="addStar"></a>

## addStar(element)
Adds a star to the given element by calling the modifyStar function with the 'add' parameter.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| element | <code>HTMLElement</code> | The element to which the star will be added. |

<a name="removeStar"></a>

## removeStar(element)
Removes a star from the given element by calling the modifyStar function with the 'remove' parameter.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| element | <code>HTMLElement</code> | The element from which the star will be removed. |

<a name="modifyStar"></a>

## modifyStar(element, operation)
Modifies the required label of a given element by adding or removing a star.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| element | <code>HTMLElement</code> | The element whose label needs to be modified. |
| operation | <code>string</code> | The operation to be performed on the label. Should be either 'add' or 'remove'. |

<a name="addStars"></a>

## addStars(array)
Adds a star to each element in the given array of input names.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| array | <code>Array.&lt;string&gt;</code> | An array of input names, represented as strings. |

<a name="requiredError"></a>

## requiredError(input) ⇒ <code>Array.&lt;boolean, string&gt;</code>
Highlights the input field with a red background color, and returns an error message indicating that the input is missing.

**Kind**: global function  
**Returns**: <code>Array.&lt;boolean, string&gt;</code> - - An array containing a boolean and string value. The boolean value is always false, indicating that an error occurred. The string value is an error message indicating that the input is missing.  

| Param | Type | Description |
| --- | --- | --- |
| input | <code>string</code> | The name of the input field whose value is missing. |

<a name="RegionsObject"></a>

## RegionsObject : <code>Object</code>
An object representing discovery regions and their associated systems.

**Kind**: global typedef  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| GHub | <code>Object</code> | The Galactic Hub Project. |
| CalHub | <code>Object</code> | The Galactic Hub Calypso. |
| EisHub | <code>Object</code> | The Galactic Hub Eissentam. |
| GHub | <code>Object.&lt;string, string&gt;</code> | The systems in the Galactic Hub Project, indexed by their Glyphs. |
| CalHub | <code>Object.&lt;string, string&gt;</code> | The systems in the Galactic Hub Calypso, indexed by their Glyphs. |
| EisHub | <code>Object.&lt;string, string&gt;</code> | The systems in the Galactic Hub Eissentam, indexed by their Glyphs. |

**Example**  
```js
const regions = {
   GHub: {
       F9556C30: 'The Arm of Vezitinen',
       F9555C30: 'Canthian',
       F9555C31: 'Dexterf Sector',
       F9556C31: 'The Arm of Katteus',
       ...
   },
   CalHub: {
       F9556C30: 'Uisaor Spur',
       F9555C30: 'The Arm of Kiffeyn',
       F9555C31: 'Ilongl Cloud',
       F9556C31: 'The Arm of Taticale',
       ...
   },
   EisHub: {
       F9556C30: 'Riwala',
       F9555C30: 'Omskio Instability',
       F9555C31: 'Marcki',
       F9556C31: 'Anolamga Spur',
       ...
   }
};
```

## Constants

<dl>
<dt><a href="#generalRequiredInputIDs">generalRequiredInputIDs</a> : <code>Array.&lt;string&gt;</code></dt>
<dd><p>An array containing the IDs of all input fields that are required for the form, but are not specifically related to any particular category.</p>
</dd>
<dt><a href="#requiredInputIDs">requiredInputIDs</a> : <code>Array.&lt;string&gt;</code></dt>
<dd><p>An array containing the IDs of all input fields that are required for the form.</p>
</dd>
</dl>

## Functions

<dl>
<dt><a href="#validateReddit">validateReddit()</a> ⇒ <code>void</code></dt>
<dd><p>Validates the input value for a Reddit user name and generates wiki code for it.</p>
</dd>
<dt><a href="#capitaliseFriendCode">capitaliseFriendCode()</a></dt>
<dd><p>Capitalizes the input value of a friend code input element and calls the wikiCode function.</p>
</dd>
<dt><a href="#createCensusEntry">createCensusEntry()</a> ⇒ <code>void</code></dt>
<dd><p>Automatically checks or unchecks a checkbox to create a census entry.</p>
</dd>
<dt><a href="#requiredInputs">requiredInputs()</a> ⇒ <code>Array.&lt;boolean, string&gt;</code> | <code>boolean</code></dt>
<dd><p>Checks if all required input fields are present and not empty. Returns an error message if any input field is missing, else returns true.</p>
</dd>
<dt><a href="#forceCensusInputs">forceCensusInputs()</a></dt>
<dd><p>Adds a star to the required input fields for the census, if the census is being generated. Removes the star otherwise.</p>
</dd>
</dl>

<a name="generalRequiredInputIDs"></a>

## generalRequiredInputIDs : <code>Array.&lt;string&gt;</code>
An array containing the IDs of all input fields that are required for the form, but are not specifically related to any particular category.

**Kind**: global constant  
<a name="requiredInputIDs"></a>

## requiredInputIDs : <code>Array.&lt;string&gt;</code>
An array containing the IDs of all input fields that are required for the form.

**Kind**: global constant  
<a name="validateReddit"></a>

## validateReddit() ⇒ <code>void</code>
Validates the input value for a Reddit user name and generates wiki code for it.

**Kind**: global function  
<a name="capitaliseFriendCode"></a>

## capitaliseFriendCode()
Capitalizes the input value of a friend code input element and calls the wikiCode function.

**Kind**: global function  
<a name="createCensusEntry"></a>

## createCensusEntry() ⇒ <code>void</code>
Automatically checks or unchecks a checkbox to create a census entry.

**Kind**: global function  
<a name="requiredInputs"></a>

## requiredInputs() ⇒ <code>Array.&lt;boolean, string&gt;</code> \| <code>boolean</code>
Checks if all required input fields are present and not empty. Returns an error message if any input field is missing, else returns true.

**Kind**: global function  
**Returns**: <code>Array.&lt;boolean, string&gt;</code> \| <code>boolean</code> - - An array containing a boolean and a string value, indicating an error message if an error occurred. If all input fields are present and not empty, returns true.  
<a name="forceCensusInputs"></a>

## forceCensusInputs()
Adds a star to the required input fields for the census, if the census is being generated. Removes the star otherwise.

**Kind**: global function  

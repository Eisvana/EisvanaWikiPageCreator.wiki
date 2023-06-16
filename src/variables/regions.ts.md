## Members

<dl>
<dt><a href="#regions">regions</a> : <code>Object.&lt;string, string&gt;</code></dt>
<dd><p>A mapping of region codes to region names for huburb regions in the Galactic Hub</p></dd>
</dl>

## Typedefs

<dl>
<dt><a href="#RegionsObject">RegionsObject</a> : <code>Object</code></dt>
<dd><p>An object representing discovery regions and their associated systems.</p></dd>
</dl>

<a name="regions"></a>

## regions : <code>Object.&lt;string, string&gt;</code>
<p>A mapping of region codes to region names for huburb regions in the Galactic Hub</p>

**Kind**: global variable  
<a name="RegionsObject"></a>

## RegionsObject : <code>Object</code>
<p>An object representing discovery regions and their associated systems.</p>

**Kind**: global typedef  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| GHub | <code>Object</code> | <p>The Galactic Hub Project.</p> |
| CalHub | <code>Object</code> | <p>The Galactic Hub Calypso.</p> |
| EisHub | <code>Object</code> | <p>The Galactic Hub Eissentam.</p> |
| GHub | <code>Object.&lt;string, string&gt;</code> | <p>The systems in the Galactic Hub Project, indexed by their Glyphs.</p> |
| CalHub | <code>Object.&lt;string, string&gt;</code> | <p>The systems in the Galactic Hub Calypso, indexed by their Glyphs.</p> |
| EisHub | <code>Object.&lt;string, string&gt;</code> | <p>The systems in the Galactic Hub Eissentam, indexed by their Glyphs.</p> |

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

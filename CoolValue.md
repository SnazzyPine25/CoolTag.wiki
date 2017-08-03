# class `CoolValue`
Used to add regex into [[CoolTags|cooltag]].

`%s%`: [[CoolTag.startchar|cooltag#startchar-string]]  
`%e%`: [[CoolTag.endchar|cooltag#endchar-string]]  
`%p%`: [[CoolTag.separator|cooltag#separator-string]]  

## Variables

### .`context`: String
The regex string to use.

## Functions

### new CoolValue(*`context`*): CoolValue
#### For internal use.
| Parameter | Type |
|-----------|------|
| context | String |

### `.value(ct)`: String
| Parameter | Type | Description |
|-----------|------|-------------|
| ct | [[CoolTags|cooltag]] | The [[CoolTag|cooltag]] to use in context of the function |

Parses context string with the CoolTag.

## List of Preset values

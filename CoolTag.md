# class `CoolTag`

## Variables

### .`separator`: String
#### For internal use.
The separating character to split up arguments in tags.

### .`startchar`: String
#### For internal use.
The character that defines the beginning of a tag.

### .`endchar`: String
#### For internal use.
The character that defines the end of a tag.

### .`allowedCharacters`: String
#### For internal use. See [.setAllowedCharacters()](#setallowedcharactersallowedcharacters-cooltag).
The regex string that gets added onto the regex to define characters allowed in the tag.

### .`chainable`: Boolean
Adds certain regex to enable having tags in tags.

### .`filterEscapes`: Boolean
Whether or not to filter `\` or of the resulting string.

### .`functions`: Object<String, Function or String>
The functions to call when a tag with the first argument being the key has been found.

## Functions

### new CoolTag(*`startchar, endchar, separator, allowedCharacters`): CoolTag
#### For internal use.
| Parameter | Type | Default |
|-----------|------|---------|
| startchar | String | "{" |
| endchar | String | "}" |
| separator | String | ";" |
| allowedCharacters | Array<String or [[CoolValue|coolvalue]]> or String or [[CoolValue|coolvalue]] | [[module.exports.WORDS|module#moduleexportsa-cooltag]] |

The separating character to split up arguments in tags.

### `.setAllowedCharacters(allowedCharacters)`: CoolTag
| Parameter | Type | Description |
|-----------|------|-------------|
| allowedCharacters | Array<String or [[CoolValue|coolvalue]]> or String or [[CoolValue|coolvalue]] | Allowed characters to set |

Sets the allowed characters in a tag.

### `.escape(str)`: String
| Parameter | Type | Description |
|-----------|------|-------------|
| str | String | String to use |

Escapes characters in the string.

### `.isCoolValue(cv)`: Boolean
#### For internal use.
| Parameter | Type | Description |
|-----------|------|-------------|
| cv | * | Object to be determined |

Determines whether or not the object is a [[CoolValue|coolvalue]].

### `.redefine(...a)`: CoolTag
See [new CoolTag()](#new-cooltagstartchar-endchar-separator-allowedcharacters-cooltag).

### `.parse(str, functions, filterEscapes, chainable)`: Object
| Parameter | Type | Description |
|-----------|------|-------------|
| str | String | String to parse tags |
| functions | Object<String, Function or String> | Functions to use when parsing, overrides class variable *(Optional)* |
| filterEscapes | Boolean | Overrides class variable *(Optional)* |
| chainable | Boolean | Overrides class variable *(Optional)* |

Parses the given text.
#### Returns
| Parameter | Type | Description |
|-----------|------|-------------|
| string | String | The parsed string |
| matches | Array<Array<String>> | Matches found when parsing |
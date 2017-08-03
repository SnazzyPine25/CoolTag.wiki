# `module.exports`

## module.exports(*`...a`*): [[CoolTag|cooltag]]
See [[new CoolTag()|cooltag#new-cooltagstartchar-endchar-separator-allowedcharacters-cooltag]].

## .`tag`: [[CoolTag|cooltag]]
## .`value`: [[CoolValue|coolvalue]]

## List of Preset values

| Key | Regex | Description |
|-----|-------|-------------|
| .`ANY` | `[^%s%%e%]` | Selects all characters |
| .`ANY_NO_NEWLINES` | `[^%s%%e%\n]` | Selects all characters except newlines |
| .`NEWLINE` | `\n` | Selects newlines |
| .`WORDS` | `\w` | Selects any word characters |
| .`NON_WORDS` | `\W` | Selects any non-word characters |
| .`DIGITS` | `\d` | Selects any digit |
| .`NON_DIGITS` | `\D` | Selects any non-digit |
| .`WHITESPACE` | `\s` | Selects any whitespace characters |
| .`NON_WHITESPACE` | `\S` | Selects any non-whitespace characters |

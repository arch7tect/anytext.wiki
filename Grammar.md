Grammar is a string, containing representation of JSON object used to initialize Grammar object.

###Grammar object attributes
| name | description |
| ---- | ----------- |
| baseName | name of the default parser |
| parsers | list of root parsers definitions; parser is the entity that knows how parse input char sequence and make match nodes tree |
| emitters | list of emitters definition; emitter is the entity that knows how to transform match nodes tree to the list of lists (flat structure) |

###Parser object attributes
| name | description |
| ---- | ----------- |
| baseName | name of the base parser; it can be one of [[AtomicParsers]] or parser with **name** attribute |
| name | name of the parser; root parsers wil be registered with Grammar under this name so it can be used as base parser |
| args | JSON object for parser initialization; contains specific parser attributes, described in [[AtomicParsers]], but can contains common parser args, described below |

###Common parser args attributes
| name | description |
| ---- | ----------- |
| check | EL expression for additional check of the match; if defined, matched sequence must satisfy this expression |




 
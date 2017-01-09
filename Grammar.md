Grammar file is a string, containing representation of JSON object used to initialize Grammar object.

###Grammar object attributes
| name | description |
| ---- | ----------- |
| baseName | name of the default parser |
| parsers | list of parsers definitions |
| emitters | list of emitters definition |

###Parser object attributes
| name | description |
| ---- | ----------- |
| baseName | name of the base parser; it can be [[AtomicParser]] or parser with **name** attribute |
| name | name of the parser; root parsers wil be registered with Grammar under this name so it can be used as base parser |
| args | JSON object for parser initialization |




 
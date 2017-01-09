| name | description | parameters |
| ---- | ----------- | ---------- |
| eq | match if the sequence starts with parameter **value** | **value** - matching sequence (required, no default) |
| any | match any start subsequence of the input sequence with length from **min** to **max**; if **max** == -1 - no upper limit | **min** - min length (default: 0);<br/> **max** - max length (default: -1 - no limit) |
| set |  match any start subsequence of the input sequence with length from **min** to **max**, each element of which contains in the  **chars** | **min** - min length (default: 1);<br/> **max** - max length (default: 1, if eq -1 - no limit)<br/> **chars** - content of the set (required, no default) |
| seq | match if all **parsers** matches sequentionally | **parsers** - list of the embedded parsers |
| eos | match empty sequence (or end of string) |  |
| or | match if any of **parsers** matches input sequence |  |
| and |  |  |
| option |  |  |
| first |  |  |
| last |  |  |
| not |  |  |
| repeat |  |  |


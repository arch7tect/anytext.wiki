| name | description | parameters |
| ---- | ----------- | ---------- |
| eq | match if the sequence starts with parameter **value** | **value** - matching sequence (required, no default) |
| any | match any start subsequence of the input sequence with length from **min** to **max**; if **max** == -1 - no upper limit | **min** - min length (default: 0);<br/> **max** - max length (default: -1 - no limit) |
| set |  match any start subsequence of the input sequence with length from **min** to **max**, each element of which contained in the  **chars** | **min** - min length (default: 1);<br/> **max** - max length (default: 1, if == -1 - no limit)<br/> **chars** - content of the set (required, no default) |
| seq | match if all **parsers** matches sequentionally non-overlapped subsequencies of input sequence | **parsers** - list of the embedded parsers |
| eos | match empty sequence (or end of string) |  |
| or | match if any of **parsers** matches start subsequence of the input sequence | **parsers** - list of the embedded parsers <br/> **reduced** - match only first time, ignore other matches |
| and | match if all **parsers** matches the same start subsequence of the input sequence | **parsers** - list of the embedded parsers |
| option | match if **parser** matches or match empty subsequence of input sequence | **parser** - embedded parser |
| first | match if **parser** matches, match only first time, ignore other matches | **parser** - embedded parser |
| last | match if **parser** matches, match only last time, ignore previous matches | **parser** - embedded parser |
| not | match any start subsequence of the input sequence with length from **min** to **max** if **parser** does not match the subsequence of the input sequence, started from last element of matching subsequence | **min** - min length (default: 1);<br/> **max** - max length (default: 1, if == -1 - no limit)<br/> **parser** - embedded parser<br/> **greedy** - if true, return only last (longest) match (default: false) |
| repeat | match if the **parser** repeatedly (from **min** to **max** times) matches sequentionally non-overlapped subsequencies of input sequence  | **min** - min length (default: 1);<br/> **max** - max length (default: -1, if == -1 - no limit)<br/> **parser** - embedded parser<br/> **greedy** - if true, return only last (longest) match (default: false) |


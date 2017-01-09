| name | description | parameters |
| ---- | ----------- | ---------- |
| eq | match if the sequence starts with parameter **value** | **value** - matching sequence (required, no default) |
| any | match any sequence with length from **min** to **max**; if **max** == -1 - no upper limit | **min** - min length (default: 0);<br/> **max** - max length (default: -1 - no limit) |
| set |  match any sequence with length from **min** to **max**, each element of the sequence is element of the **chars** | **min** - min length (default: 1);<br/> **max** - max length (default: 1, if eq -1 - no limit)<br/> **chars** - content of the set (required, no default) |
| seq |  |  |
| eos |  |  |
| or |  |  |
| and |  |  |
| option |  |  |
| first |  |  |
| last |  |  |
| not |  |  |
| repeat |  |  |


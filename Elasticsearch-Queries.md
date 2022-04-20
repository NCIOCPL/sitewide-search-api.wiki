# Autosuggest

```json
{
    "query": {
        "bool": {
            "filter": [ { "term": { "language": { "value": "<LANG_CODE>" } } } ],
            "must": [ { "match": { "term": { "query": "<TERM>" } } } ]
        }
    },
    "size": 25,
    "sort": [ { "weight": { "order": "desc" } } ],
    "_source": { "includes": [ "term" ] }
}
```

- `<LANG_CODE>` is the two-character language code ("en" or "es").
- `<TERM>` is the term being searched for.


# Search 

The search query has four different bodies, depending on the language and collection (`cgov` vs. `doc`).

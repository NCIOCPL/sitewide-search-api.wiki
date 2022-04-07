# Autosuggest

```json
{
    "query": {
        "bool": {
            "filter": [
                {
                    "term": {
                        "language": {
                            "value": "en"
                        }
                    }
                }
            ],
            "must": [
                {
                    "match": {
                        "term": {
                            "query": "tumor"
                        }
                    }
                }
            ]
        }
    },
    "size": 25,
    "sort": [ { "weight": { "order": "desc" } } ],
    "_source": { "includes": [ "term" ] }
}
```

# Search 

The search query has four different bodies, depending on the language and collection (`cgov` vs. `doc`).

- `<SEARCH_STRING>` is the string being searched for (all queries).
- `<SITE_URL>` is the url (e.g. `physics.cancer.gov` or `www-test-acsf.cancer.gov/rare-brain-spine-tumor/espanol`) the search is constrained to (DOC queries only).


# English CGov Search

```
{
    "boosting": {
        "negative_boost": 0.5,
        "negative": {
            "bool": {
                "should": [
                    {
                        "bool": {
                            "must": [
                                { "terms": { "searchurl": [ "2012", "2011", "2010", "2013" ] } },
                                { "prefix": { "searchurl.raw": { "value": "www.cancer.gov/news-events/press-releases/" } } }
                            ]
                        }
                    },
                    { "prefix": { "searchurl.raw": { "value": "www.cancer.gov/news-events/media-resources/multicultural/lifelines/" } } },
                    { "match": { "searchurl": { "query": "video" } } }
                ]
            }
        },
        "positive": {
            "bool": {
                "must": [
                    {
                        "bool": {
                            "should": [
                                { "term": { "metatag.content-language": { "value": "en" } } },
                                {
                                    "bool": {
                                        "must_not": [
                                            { "exists": { "field": "metatag.content-language" } }
                                        ]
                                    }
                                }
                            ]
                        }
                    },
                    {
                        "bool": {
                            "should": [
                                { "match": { "content": { "operator": "and", "query": "<SEARCH_STRING>", "boost": 1.0 } } },
                                { "match_phrase": { "content": { "query": "<SEARCH_STRING>", "boost": 1.0 } } },
                                { "match_phrase": { "searchtitle": { "query": "<SEARCH_STRING>", "boost": 1.0 } } },
                                { "match": { "searchtitle": { "query": "chicken", "<SEARCH_STRING>": 1.0 } } },
                                {
                                    "bool": {
                                        "should": [
                                            { "match": { "metatag.description": { "query": "<SEARCH_STRING>", "boost": 0.01 } } },
                                            { "match_phrase": { "metatag.description": { "query": "<SEARCH_STRING>", "boost": 0.01 } } }
                                        ]
                                    }
                                }
                            ]
                        }
                    }
                ],
                "should": [
                    { "term": { "type": { "value": "text/html", "boost": 4.0 } } },
                    { "match": { "metatag.dcterms.type": { "query": "pdqcancerinfosummary", "boost": 1.2 } } },
                    { "match": { "metatag.dcterms.type": { "query": "cgovcancertypehome", "boost": 1.2 } } },
                    {
                        "bool": {
                            "should": [
                                { "term": { "host": { "value": "www.cancer.gov", "boost": 10.0 } } }
                            ]
                        }
                    }
                ]
            }
        }
    }
}
```

# Spanish CGov Search

```
{
    "bool": {
        "must": [
            { "term": { "metatag.content-language": { "value": "es" } } },
            {
                "bool": {
                    "should": [
                        { "match": { "content.es": { "operator": "and", "query": "<SEARCH_STRING>", "boost": 1.0 } } },
                        { "match": { "searchtitle.es": { "query": "<SEARCH_STRING>", "boost": 1.0 } } },
                        { "match": { "searchurl.es": { "query": "<SEARCH_STRING>", "boost": 1.0 } } },
                        {
                            "bool": {
                                "should": [
                                    { "match": { "metatag.description.es": { "query": "<SEARCH_STRING>", "boost": 0.01 } } }
                                ]
                            }
                        }
                    ]
                }
            }
        ],
        "should": [
            { "term": { "type": { "value": "text/html", "boost": 1.0 } } },
            { "match": { "metatag.dcterms.type": { "query": "pdqcancerinfosummary", "boost": 1.2 } } },
            { "match": { "metatag.dcterms.type": { "query": "cgovcancertypehome", "boost": 1.2 } } },
            {
                "bool": {
                    "should": [
                        { "term": { "host": { "value": "www.cancer.gov", "boost": 1.0 } } }
                    ]
                }
            }
        ]
    }
}
```

# English DOC site search

```
{
    "bool": {
        "filter": [
            {
                "bool": {
                    "should": [
                        { "term": {"metatag.content-language": { "value": "en" } } },
                        { "bool": {
                                "must_not": [
                                    { "exists": { "field": "metatag.content-language" } }
                                ]
                            }
                        }
                    ]
                }
            }
        ],
        "must": [
            {
                "bool": {
                    "must": [
                        { "exists": { "field": "searchtitle" } },
                        { "prefix": { "searchurl.raw": { "value": "<SITE_URL>" } } }
                    ]
                }
            },
            {
                "bool": {
                    "should": [
                        { "match": { "content": { "operator": "and", "query": "<SEARCH_STRING>", "boost": 2.0 } } },
                        { "match": { "searchtitle": { "query": "<SEARCH_STRING>", "boost": 2.0 } } },
                        { "match": { "searchurl": { "query": "<SEARCH_STRING>", "boost": 3.0 } } },
                        { "match_phrase": { "content": { "query": "<SEARCH_STRING>", "boost": 3.0 } } },
                        {
                            "bool": {
                                "should": [
                                    { "match": { "metatag.description": { "query": "<SEARCH_STRING>", "boost": 0.01 } } }
                                ]
                            }
                        }
                    ]
                }
            }
        ],
        "should": [
            {
                "term": { "type": { "value": "text/html", "boost": 2.0 } }
            }
        ]
    }
}
```

# Spanish DOC site search

```
{
    "bool": {
        "filter": [
            { "term": { "metatag.content-language": { "value": "es" } } }
        ],
        "must": [
            {
                "bool": {
                    "must": [
                        { "exists": { "field": "searchtitle" } },
                        { "prefix": { "searchurl.raw": { "value": "<SITE_URL>" } } }
                    ]
                }
            },
            {
                "bool": {
                    "should": [
                        { "match": { "content.es": { "operator": "and", "query": "<SEARCH_STRING>", "boost": 1.0 } } },
                        { "match": { "searchtitle.es": { "query": "<SEARCH_STRING>", "boost": 1.0 } } },
                        { "match": { "searchurl.es": { "query": "<SEARCH_STRING>", "boost": 1.0 } } },
                        { "match_phrase": { "content.es": { "query": "<SEARCH_STRING>", "boost": 1.0 } } },
                        {
                            "bool": {
                                "should": [
                                    { "match": { "metatag.description.es": { "query": "<SEARCH_STRING>", "boost": 0.01 } } }
                                ]
                            }
                        }
                    ]
                }
            }
        ],
        "should": [
            { "term": { "type": { "value": "text/html", "boost": 1.0 } } }
        ]
    }
}
```

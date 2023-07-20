# Autosuggest

- `<LANG_CODE>` is the two-character language code ("en" or "es").
- `<TERM>` is the term being searched for.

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



# Search 

The search query has four different bodies, depending on the language and collection (`cgov` vs. `doc`).

- `<TERM>` is the term to searched for.
- `<SITE_n>` is a site to which results should restricted.

## CGOV collection, English

Implemented in [ESCGovEnglishSitewideSearchQueryBuilder](https://github.com/NCIOCPL/sitewide-search-api/blob/develop/src/NCI.OCPL.Api.SiteWideSearch/Services/ESSearch/ESCGovEnglishSitewideSearchQueryBuilder.cs)

```json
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
                                { "match": { "content": { "operator": "and", "query": "<TERM>", "boost": 1.0 } } },
                                { "match_phrase": { "content": { "query": "<TERM>", "boost": 1.0 } } },
                                { "match_phrase": { "searchtitle": { "query": "<TERM>", "boost": 1.0 } } },
                                { "match": { "searchtitle": { "query": "<TERM>", "boost": 1.0 } } },
                                {
                                    "bool": {
                                        "should": [
                                            { "match": { "metatag.description": { "query": "<TERM>", "boost": 0.01 } } },
                                            { "match_phrase": { "metatag.description": { "query": "<TERM>", "boost": 0.01 } } }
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

## CGOV collection, Spanish

Implemented in [ESCGovSpanishSitewideSearchQueryBuilder](https://github.com/NCIOCPL/sitewide-search-api/blob/develop/src/NCI.OCPL.Api.SiteWideSearch/Services/ESSearch/ESCGovSpanishSitewideSearchQueryBuilder.cs)

```json
{
    "bool": {
        "must": [
            { "term": { "metatag.content-language": { "value": "es" } } },
            {
                "bool": {
                    "should": [
                        { "match": { "content.es": { "operator": "and", "query": "<TERM>", "boost": 1.0 } } },
                        { "match": { "searchtitle.es": { "query": "<TERM>", "boost": 1.0 } } },
                        { "match": { "searchurl.es": { "query": "<TERM>", "boost": 1.0 } } },
                        {
                            "bool": {
                                "should": [
                                    { "match": { "metatag.description.es": { "query": "<TERM>", "boost": 0.01 } } }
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

## DOC collection, English

Implemented in [ESDocEnglishSitewideSearchQueryBuilder](https://github.com/NCIOCPL/sitewide-search-api/blob/develop/src/NCI.OCPL.Api.SiteWideSearch/Services/ESSearch/ESDocEnglishSitewideSearchQueryBuilder.cs)

```json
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
                        { "exists": { "field": "searchtitle" } }
                    ],
                    "should": [
                        { "prefix": { "searchurl.raw": { "value": "<SITE_1>" } } },
                        { "prefix": { "searchurl.raw": { "value": "<SITE_2>" } } }
                    ],
                    "minimum_should_match": 1
                }
            },
            {
                "bool": {
                    "should": [
                        { "match": { "content": { "operator": "and", "query": "<TERM>", "boost": 2.0 } } },
                        { "match": { "searchtitle": { "query": "<TERM>", "boost": 2.0 } } },
                        { "match": { "searchurl": { "query": "<TERM>", "boost": 3.0 } } },
                        { "match_phrase": { "content": { "query": "<TERM>", "boost": 3.0 } } },
                        {
                            "bool": {
                                "should": [
                                    { "match": { "metatag.description": { "query": "<TERM>", "boost": 0.01 } } }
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

## DOC collection, Spanish

Implemented in [ESDocSpanishSitewideSearchQueryBuilder](https://github.com/NCIOCPL/sitewide-search-api/blob/develop/src/NCI.OCPL.Api.SiteWideSearch/Services/ESSearch/ESDocSpanishSitewideSearchQueryBuilder.cs)

```json
{
    "bool": {
        "filter": [
            { "term": { "metatag.content-language": { "value": "es" } } }
        ],
        "must": [
            {
                "bool": {
                    "must": [
                        { "exists": { "field": "searchtitle" } }
                    ],
                    "should": [
                        { "prefix": { "searchurl.raw": { "value": "<SITE_1>" } } },
                        { "prefix": { "searchurl.raw": { "value": "<SITE_2>" } } }
                    ],
                    "minimum_should_match": 1
                }
            },
            {
                "bool": {
                    "should": [
                        { "match": { "content.es": { "operator": "and", "query": "<TERM>", "boost": 1.0 } } },
                        { "match": { "searchtitle.es": { "query": "<TERM>", "boost": 1.0 } } },
                        { "match": { "searchurl.es": { "query": "<TERM>", "boost": 1.0 } } },
                        { "match_phrase": { "content.es": { "query": "<TERM>", "boost": 1.0 } } },
                        {
                            "bool": {
                                "should": [
                                    { "match": { "metatag.description.es": { "query": "<TERM>", "boost": 0.01 } } }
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

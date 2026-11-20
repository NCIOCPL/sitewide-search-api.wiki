## Autosuggest

- `<LANG_CODE>` is the two-character language code (`en` or `es`).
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

### Explained:

- Filters suggestions to the selected language: English (`en`) or Spanish (`es`).
- Searches the entered term across the `term` field.
- Returns up to 25 matching suggestions.
- Orders the suggestions by weight, with the highest-weighted terms first.
- Returns only the `term` value, rather than other stored details.

## Search

The search query has four different bodies, depending on the language and collection (`cgov` vs. `doc`).

- `<TERM>` is the term being searched for.
- `<SITE_n>` is a site for limiting the search results.

### Explained:

- Determines which search query to use based on the language and collection:
  - `cgov` searches the main Cancer.gov website collection.
  - `doc` searches a limited collection of documents from configured website areas.
- Uses the entered search term to find matches in fields such as page content, titles, URLs, and descriptions.
- Applies ranking preferences to influence which relevant results appear higher.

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

### Explained:

- Searches English-language Cancer.gov content for the entered search term.
- Matches the term across page content, page titles, and page descriptions.
- Promotes certain types of pages:
  - Gives HTML pages (`text/html`) a 4.0 ranking boost.
  - Gives cancer information summaries (`pdqcancerinfosummary`) a 1.2 ranking boost.
  - Gives cancer type home pages (`cgovcancertypehome`) a 1.2 ranking boost.
  - Gives pages hosted at `www.cancer.gov` a 10.0 ranking boost.
- Reduces the ranking of specific older or media-oriented content by 50%:
  - Press releases whose URLs begin with `www.cancer.gov/news-events/press-releases/` and contain one of these year markers: `2010`, `2011`, `2012`, or `2013`.
  - Cultural and media-resource pages whose URLs begin with `www.cancer.gov/news-events/media-resources/multicultural/lifelines/`.
  - Pages whose URLs match content identified as `video`.
- Allows English pages and pages that do not specify a content language.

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

### Explained:

- Searches Spanish-language Cancer.gov content for the entered search term.
- Matches the term across Spanish page content, page titles, URLs, and descriptions.
- Promotes certain types of pages:
  - Gives HTML pages (`text/html`) a 1.0 ranking boost.
  - Gives cancer information summaries (`pdqcancerinfosummary`) a 1.2 ranking boost.
  - Gives cancer type home pages (`cgovcancertypehome`) a 1.2 ranking boost.
  - Gives pages hosted at `www.cancer.gov` a 1.0 ranking boost.
- Does not include any explicit ranking reductions.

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

### Explained:

- Searches English-language documents from approved website areas.
- Limits results to URLs beginning with either of the configured site prefixes: `<SITE_1>` or `<SITE_2>`.
- Requires each matching page to have a search title.
- Matches the term across page content, page titles, URLs, and descriptions.
- Promotes matches based on where the term appears:
  - Body content matches receive a 2.0 ranking boost.
  - Page title matches receive a 2.0 ranking boost.
  - URL matches receive a 3.0 ranking boost.
  - Exact phrases in page content receive a 3.0 ranking boost.
  - Page description matches receive a 0.01 ranking boost.
  - HTML pages (`text/html`) receive a 2.0 ranking boost.
- Allows English pages and pages that do not specify a content language. Pages explicitly marked as another language are excluded.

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
            { "term": { "type": { "value": "text/html", "boost": 1.0 } }
        ]
    }
}
```

### Explained:

- Searches Spanish-language documents from approved website areas.
- Limits results to URLs beginning with either of the configured site prefixes: `<SITE_1>` or `<SITE_2>`.
- Requires each matching page to have a Spanish search title.
- Matches the term across Spanish page content, page titles, URLs, and descriptions.
- Promotes matches based on where the term appears:
  - Spanish body content matches receive a 1.0 ranking boost.
  - Spanish page title matches receive a 1.0 ranking boost.
  - Spanish URL matches receive a 1.0 ranking boost.
  - Exact phrases in Spanish page content receive a 1.0 ranking boost.
  - Spanish page description matches receive a 0.01 ranking boost.
  - HTML pages (`text/html`) receive a 1.0 ranking boost.
- Does not include any explicit ranking reductions.
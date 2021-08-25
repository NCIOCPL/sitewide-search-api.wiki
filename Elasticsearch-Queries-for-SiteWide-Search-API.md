# Sitewide Search Queries:

## Search Queries:

### CancerGov Search Queries

English: [search_cgov_en.mustache](https://github.com/NCIOCPL/elasticsearch_config/blob/master/elastic/etc/scripts/cgov/search_cgov_en.mustache)


```json 
{
    "query": {
      "boosting": {
        "positive": {
          "bool": {
            "must": [
           {"bool": {
                    "should": [
                      {
                        "term": {
                          "metatag.content-language": "en"
                        }
                      },
                      {"bool": {
                          "must_not": {
                              "exists": {
                                  "field": "metatag.content-language"
                                      }
                                  }
                              }
                      }
                    ]
                  }},
                 {
                "bool": {
                  "should": [
                    {
                      "match": {
                        "content": {
                          "query": "{{my_value}}",
                          "operator": "and",
                          "boost": 1
                        }
                      }
                    },
                    {
                      "match_phrase": {
                        "content": {
                          "query": "{{my_value}}",
                          "boost": 1
                        }
                      }
                    },
                   {
                      "match_phrase": {
                        "searchtitle": {
                          "query": "{{my_value}}",
                          "boost": 1
                        }
                      }
                    },
                    {
                      "match": {
                        "searchtitle": {
                          "query": "{{my_value}}",
                          "boost": 1
                        }
                      }
                    },
                    {
                      "bool": {
                        "should": [
                          {
                            "match": {
                              "metatag.description": {
                                "query": "{{my_value}}",
                                "boost": 0.01
                              }
                            }
                          },
                         {
                            "match_phrase": {
                              "metatag.description": {
                                "query": "{{my_value}}",
                                "boost": 0.01
                              }
                            }
                          }
                        ]
                      }
                    }
                  ]
                }
              }
            ],
            "should": [
              {
                "term": {
                  "type": {
                    "value": "text/html",
                    "boost": 4
                  }
                }
              },
              { "match": { "metatag.dcterms.type": {  "query": "pdqcancerinfosummary","boost": 1.2}}},
              { "match": { "metatag.dcterms.type": {  "query": "cgovcancertypehome","boost": 1.2}}},
              {
                "bool": {
                  "should": [
                    {
                      "term": {
                        "host": {
                          "value": "www.cancer.gov",
                          "boost": 10
                        }
                      }
                    }
                  ]
                }
              }
            ]
          }
        },
        "negative": {
          "bool": {
            "should": [
              {
                "bool": {
                  "must": [
                    {
                      "terms": {
                        "searchurl": [
                          "2012",
                          "2011",
                          "2010",
                          "2013"
                        ]
                      }
                    },
                    {
                      "prefix": {
                        "searchurl.raw": "www.cancer.gov/news-events/press-releases/"
                      }
                    }
                  ]
                }
              },
              {
                "prefix": {
                  "searchurl.raw": "www.cancer.gov/news-events/media-resources/multicultural/lifelines/"
                }
              },
              {
                "match": {
                  "searchurl": "video"
                }
              }
            ]
          }
        },
        "negative_boost": 0.5
      }
    },
"_source":  "{{#toJson}}my_fields{{/toJson}}"
, "size":  "{{my_size}}"
,"from": "{{my_from}}"
, "sort":["_score", "url"]}
```

Spanish: [search_cgov_es.mustache](https://github.com/NCIOCPL/elasticsearch_config/blob/master/elastic/etc/scripts/cgov/search_cgov_es.mustache)


```json
 {
 "query": {
      "bool": {
        "must": [
            {"term":{"metatag.content-language": "es"}},
          {
            "bool": {
              "should": [
                {
                  "match": {
                    "content.es": {
                      "query": "{{my_value}}",
                      "operator": "and",
                      "boost": 1
                    }
                  }
                },
                {
                  "match": {
                    "searchtitle.es": {
                      "query": "{{my_value}}",
                      "boost": 1
                    }
                  }
                },
                {
                  "match": {
                    "searchurl.es": {
                      "query": "{{my_value}}",
                      "boost": 1
                    }
                  }
                },
                {
                  "bool": {
                    "should": [
                      {
                        "match": {
                          "metatag.description.es": {
                            "query": "{{my_value}}",
                            "boost": 0.01
                          }
                        }
                      }
                    ]
                  }
                }
              ]
            }
          }
        ],
        "should": [
          {
            "term": {
              "type": {
                "value": "text/html",
                "boost": 1
              }
            }
          },
        { "match": { "metatag.dcterms.type": {  "query": "pdqcancerinfosummary","boost": 1.2}}},
        { "match": { "metatag.dcterms.type": {  "query": "cgovcancertypehome","boost": 1.2}}},
          {
            "bool": {
              "should": [
                {
                  "term": {
                    "host": {
                      "value": "www.cancer.gov",
                      "boost": 1
                    }
                  }
                }
              ]
            }
          }
        ]
      }
    },
"_source":  "{{#toJson}}my_fields{{/toJson}}"
, "size":  "{{my_size}}"
,"from": "{{my_from}}"
, "sort":["_score", "url"]
  }
```

DOC Search Queries:

English: [search_doc_en.mustache](https://github.com/NCIOCPL/elasticsearch_config/blob/master/elastic/etc/scripts/cgov/search_doc_en.mustache)

```json
{     "query": {
    "bool": {
   "filter":
        {"bool": {
        "should": [
          {
            "term": {
              "metatag.content-language": "en"
            }
          },
          {"bool": {
              "must_not": {
                  "exists": {
                      "field": "metatag.content-language"
                          }
                      }
                  }
          }
        ]
      }}
    ,
      "must": [
          {"bool": 
              {"must":
              [
              {"exists": {"field": "searchtitle" }},
              {"prefix": {"searchurl.raw": "{{my_site}}" } }
              ]
          }},
        {
          "bool": {
            "should": [
              {
                "match": {
                  "content": {
                    "query": "{{my_value}}",
                    "operator": "and",
                    "boost": 2
                  }
                }
              },
              {
                "match": {
                  "searchtitle": {
                    "query": "{{my_value}}",
                    "boost": 2
                  }
                }
              },
              {
                "match": {
                  "searchurl": {
                    "query": "{{my_value}}",
                    "boost": 3
                  }
                }
              },
              {
                "match_phrase": {
                  "content": {
                    "query": "{{my_value}}",
                    "boost": 3
                  }
                }
              },
              {
                "bool": {
                  "should": [
                    {
                      "match": {
                        "metatag.description": {
                          "query": "{{my_value}}",
                          "boost": 0.01
                        }
                      }
                    }
                  ]
                }
              }
            ]
          }
        }
      ],
      "should": [
        {
          "term": {
            "type": {
              "value": "text/html",
              "boost": 2
            }
          }
        }
      ]
    }},
"_source":  "{{#toJson}}my_fields{{/toJson}}"
, "size":  "{{my_size}}"
,"from": "{{my_from}}"
, "sort":["_score", "url"]}
```
 
Spanish: [search_doc_es.mustache](https://github.com/NCIOCPL/elasticsearch_config/blob/master/elastic/etc/scripts/cgov/search_doc_es.mustache)

```json
{     "query": {
    "bool": {
        "filter": {"term":{"metatag.content-language": "es"}},
  "must": [
          {"bool": 
              {"must":
              [
              {"exists": {"field": "searchtitle" }},
              {"prefix": {"searchurl.raw": "{{my_site}}" } }
              ]
          }},
        {
          "bool": {
            "should": [
              {
                "match": {
                  "content.es": {
                    "query": "{{my_value}}",
                    "operator": "and",
                    "boost": 1
                  }
                }
              },
              {
                "match": {
                  "searchtitle.es": {
                    "query": "{{my_value}}",
                    "boost": 1
                  }
                }
              },
              {
                "match": {
                  "searchurl.es": {
                    "query": "{{my_value}}",
                    "boost": 1
                  }
                }
              },
              {
                "match_phrase": {
                  "content.es": {
                    "query": "{{my_value}}",
                    "boost": 1
                  }
                }
              },
              {
                "bool": {
                  "should": [
                    {
                      "match": {
                        "metatag.description.es": {
                          "query": "{{my_value}}",
                          "boost": 0.01
                        }
                      }
                    }
                  ]
                }
              }
            ]
          }
        }
      ],
      "should": [
        {
          "term": {
            "type": {
              "value": "text/html",
              "boost": 1
            }
          }
        }
      ]
    }
  },
"_source":  "{{#toJson}}my_fields{{/toJson}}"
, "size":  "{{my_size}}"
,"from": "{{my_from}}"
, "sort":["_score", "url"]}
```


## Autosuggest Queries

English: [suggest_cgov_en.mustache](https://github.com/NCIOCPL/elasticsearch_config/blob/master/elastic/etc/scripts/autosg/suggest_cgov_en.mustache)

```json
{
    "query":
        {
        "bool" : {
            "filter": {"term": {"language": "en"}},
            "must" : {
            "match": {
                "term": "{{searchstring}}"
            }}
            }
            },
            "sort":{"weight":"desc"}
        , "_source": ["term"]
        , "size":  "{{my_size}}"}
```

Spanish: [suggest_cgov_es.mustache](https://github.com/NCIOCPL/elasticsearch_config/blob/master/elastic/etc/scripts/autosg/suggest_cgov_es.mustache)

```json
{
        "query":
        {
        "bool" : {
            "filter": {"term": {"language": "es"}},
            "must" : {
            "match": {
                "term": "{{searchstring}}"
            }}
            }
            },
            "sort":{"weight":"desc"}
        , "_source": ["term"]
        , "size":  "{{my_size}}" }
```
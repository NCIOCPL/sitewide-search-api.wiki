
## Search Requirements - Scoring and Boosting

Originally from: [Search Requirement - Scoring and Boosting](https://collaborate.nci.nih.gov/display/OCECTBWIKI/Search+Requirements+-+Scoring+and+Boosting) in Collaborate

### CGov Rules

1	
The system shall return search results based upon ranking rules
 
 	 
1.1	
The system shall rank WCMS sites higher than non-WCMS sites.
 	 
1.2	
The system shall display search results based upon the format of the content.
 	 
1.2.1	
The system shall rank HTML/text (Mime type) #1, higher than file types requiring an application to open
 	 
1.2.2	
The system shall rank PDF file types #2, after mime type and before other file types requiring an application to open
 	 
1.2.3	
The system shall rank non-PDF file types requiring applications to open (e.g., .doc, .xls, .ppt) #3
 	 
1.2.4	
The system shall not include jpg, gif, other image files in search
 	 
1.3	
The system shall rank and display content based relevance, using number of fields matched (i.e., the higher the number of matches, the more relevant)
 	 
1.3.1	
Ranking shall be done in this order (weighted frequency, most common). 
Title (LongTitle)
BrowserTitle
Metakeyword
LongDescription
URL
MetaDescription
Text (content of the page itself)
Top_Lines (first paragraph - x first lines)
 	 
1.3.2	The system shall enable content owners to modify the search ranking behavior by tweaking certain ranked fields, e.g., Metakeywords or MetaDescription to push content up or down in the search results	 	 
 	 	 	 
 	
Ranking: Display within the first 10 results for most frequently searched things (e.g., breast cancer):
Summary Content (PDQs)
CTHPs	 
 	Ranking: Give less weight to/push down Press Releases greater than or equal to 2 years old	
 	 
 	Phrases are ranked higher in scoring and are displayed first. Putting double quotations around the phrase ("breast cancer" will return only phrase results (not single word "breast" or "cancer"))	 	 

 	The system shall search the body field and body slot for content.  (The system shall not treat language, banner, footer, left nav, main nav as content for search purposes.) 	 	 

 	The system currently returns English and Spanish results if searching in English	 	 
 	The system currently returns only Spanish results if searching in Spanish	 
	 
 	The system currently only supports stemming (tense/forms of same word, e.g., run, ran, running) in English.  It does not support stemming in Spanish	 	 

 	The system shall employ "stop words," stopping search on certain words (e.g., "the") in English only
	 	 
 	The system shall support searching theasaurus words (not currently in use)	
 	 
 	Search will match without regards to accents on letters (Spanish)	 	 


## Concerns for testing


- Weighting ([Issue #62](https://github.com/NCIOCPL/sitewide-search-api/issues/62))
  - Certain page types expected to be in the top 10

- Word boundaries  ([Issue #63](https://github.com/NCIOCPL/sitewide-search-api/issues/63))
  - How do they affected expected results.

- Special terms (e.g. HER2)  ([Issue #64](https://github.com/NCIOCPL/sitewide-search-api/issues/64))

- Handling of special characters (e.g. é, ä, etc.)  ([Issue #65](https://github.com/NCIOCPL/sitewide-search-api/issues/65))

- Does English return Spanish content?  (Should not.) ([Issue #66](https://github.com/NCIOCPL/sitewide-search-api/issues/66))

- For cgov collection, return of results outside www.cancer.gov  ([Issue #67](https://github.com/NCIOCPL/sitewide-search-api/issues/67))
- for doc collection  ([Issue #68](https://github.com/NCIOCPL/sitewide-search-api/issues/68))
   - Return of results limited to the specific singe site selected.
   - **(Future)** Results limited to the multiple sites selected.

- Site filter inputs (Issues [#68](https://github.com/NCIOCPL/sitewide-search-api/issues/69) & [#70](https://github.com/NCIOCPL/sitewide-search-api/issues/70)))
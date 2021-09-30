# CancerGov "Collection"

1. The system shall return search results based upon ranking rules
   1. The system shall rank WCMS sites higher than non-WCMS sites.
   2. The system shall display search results based upon the format of the content.
      1. The system shall rank HTML/text (Mime type) #1, higher than file types requiring an application to open
      2. The system shall rank PDF file types #2, after mime type and before other file types requiring an application to open
      3. The system shall rank non-PDF file types requiring applications to open (e.g., .doc, .xls, .ppt) #3
      4. The system shall not include jpg, gif, other image files in search
   3. The system shall rank and display content based relevance, using number of fields matched (i.e., the higher the number of matches, the more relevant)
      1. Ranking shall be done in this order (weighted frequency, most common).
         * Title (LongTitle)
         * BrowserTitle
         * Metakeyword
         * LongDescription
         * URL
         * MetaDescription
         * Text (content of the page itself)
         * Top_Lines (first paragraph - x first lines)
      2. The system shall enable content owners to modify the search ranking behavior by tweaking certain ranked fields, e.g., Metakeywords or MetaDescription to push content up or down in the search results

            Ranking: Display within the first 10 results for most frequently searched things (e.g., breast cancer):
            * Summary Content (PDQs)
            * CTHPs

            Ranking: Give less weight to/push down Press Releases greater than or equal to 2 years old

            Phrases are ranked higher in scoring and are displayed first. Putting double quotations around the phrase ("breast cancer" will return only phrase results (not single word "breast" or "cancer"))

            The system shall search the body field and body slot for content.  (The system shall not treat language, banner, footer, left nav, main nav as content for search purposes.)

            The system currently returns English and Spanish results if searching in English

            The system currently returns only Spanish results if searching in Spanish

            The system currently only supports stemming (tense/forms of same word, e.g., run, ran, running) in English.  It does not support stemming in Spanish

            The system shall employ "stop words," stopping search on certain words (e.g., "the") in English only

            The system shall support searching theasaurus words (not currently in use)

            Search will match without regards to accents on letters (Spanish)

# DOC "Collection"

    (coming soon)
This is the Google-like search application for Liferay CE & DXP. The code was originally created for the blog series:

 * [Part 1: Creating a google like search](https://web.liferay.com/web/petteri.karttunen/blog/-/blogs/creating-a-google-like-search)
 * [Part 2: Filter by structure and document type](https://web.liferay.com/web/petteri.karttunen/blog/-/blogs/creating-a-google-like-search-part-ii-filter-by-structure-and-document-type)
 * [Part 3: Autocompletion and suggestions](https://web.liferay.com/web/petteri.karttunen/blog/-/blogs/creating-a-google-like-search-part-iii-autocompletion-suggestions)
 * [Part 4: Query tuning and Lucene syntax](https://web.liferay.com/web/petteri.karttunen/blog/-/blogs/creating-a-google-like-search-part-iv-query-tuning-and-lucene-syntax)
 * [Part 5: Finale](https://web.liferay.com/web/petteri.karttunen/blog/-/blogs/creating-a-google-like-search-part-v-finale)

A lot has evolved since those days so don't expect the code to match the blog anymore.

This project served many purposes for me. I wanted to experiment with SOY & Metal.JS (which are a really great combination), practise writing for OSGi but more importantly: I wanted to have a better control over relevancy, support for Boolean operators and Lucene syntax as well keyword suggestions (autocompletion) and some other features missing in the standard search portlet.

## Current Application Features

* Google like appearance and UX
* Completely ajaxed interface (no page transitions)
* 5 selectable search result layouts
* Sortable search results (not available in default Liferay search)
* Bookmarkable searches with short urls which can easily be collected to Google Analytics
* Keyword suggestions (autocompletion) using configurable aggregate suggester (phrase and completion suggesters)
* Automatic alternate search 
* Support for Boolean operators and Lucene syntax
* Straight from UI configurable:
    * Asset types to search for
    * Facets (aggregations) to retrieve
    * Sort fields (define any sortable field)
    * Rule based query building engine with for example keyword matching support
    * Fields to search for and their boostings
    * Suggesters
* Possibility to use user contextual information to improve relevancy. Current modules:
  *  Audience targeting
  *  Geolocation
* Possibility to tag/highlight result items based on field matching.
* Ability to include non-Liferay resources in the search results
* Componented API and  modular design allowing to easily extend core functionalities or create other custom UI clients

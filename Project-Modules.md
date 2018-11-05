
## gsearch-core-api 
Core API module for the backend logic.

## gsearch-core-impl 
Core Implementation module for the backend logic.

## gsearch-query-api 
This module contains contains the extension for portal search API's StringQuery type, the QueryStringQuery query type.  

## gsearch-web 
UI module written using SOY & Metal.js.

## gsearch-mini-web 
Miniportlet for adding a search field into a theme. Please see the gsearch-test-theme for an example.

## gsearch-highligh-result-item-by-tag 
An item highlighter example module adding possibility to highlight items on the result list if they have certain tags. This module is utilizing the GSearch  ResultItemProcessor API. 

## gsearch-query-contributor-audience-targeting
Audience Targeting module enabling result items boosting if they match current user's segments. This module is using the GSearch QueryContributor API

## gsearch-geolocation
This module includes tools to index geolocation data, watch the results on the Google Maps and make increase relevancy of contents geographically closer to you. This module is using the GSearch QueryContributor API

## gsearch-more-like-this
This module shows a list of related contents for a content shown on an Asset Publisher. This is meant to be used on GSearch view page but can be used independently as long as GSearch core modules are installed. For configuration see https://github.com/peerkar/liferay-gsearch/wiki/Configuration#more-like-this-portlet-configuration  

## Custom Elasticsearch adapter (external repo)
A custom Elasticsearch adapter implementing Elasticsearch QueryStringQuery translator into Liferay portal search API. It has also index setting customizations: custom analyzers for keyword suggester and ascii folding filter for the title, description and content fields to better support non-ascii characters (for us non English speaking people).

## 7.0
Please see the adapter for 7.0 in its' [own repo](https://github.com/peerkar/gsearch-elasticsearch-adapter).

## 7.1

Please see the Liferay portal fork and branch *gsearch-7.1.0-ga1* [here] (https://github.com/peerkar/liferay-portal). Features of this customized adapter, in brief:

* Added full support for *QueryStringQuery* and *DecayFunctionScoreQuery*
* Custom spellchecking / suggestion index writer and suggester which use their own index instead of using the same index as all the Liferay documents (default behaviout in 7.1 GA1)
* Default adapter suggester bugfix


## General

Since GSearch core version 5, default configuration with examples are installed automatically for all the modules.

There's some basic documentation below but the ultimate source of information is the source code of this application and Elasticsearch documentation. For query configuration options, please also see the Elasticsearch Query DSL documentation.

Configuration syntax is JSON and it should be noticed that the validity is not checked on configuration save. It is recommended to use some of the available online syntax checkers when changing the configuration. If you are having problems with configuration (portlet stops working) it's usually because of malformed JSON. Note also that field names and values are __case sensitive__.

You can find the default core configurations [here](https://github.com/peerkar/liferay-gsearch/tree/master/gsearch-core-impl/src/main/resources/configs)

## Available Configuration Variables

 Depending on the configuration, following variables can be used:

* __$\_keywords\_$__ (Search keywords)
* __$\_language_id\_$__ (Current user's language id, for example 'fi_FI'
* __$\_now_yyyy-mm-dd\_$__ (Current time in format yyyy-MM-dd)


## Suggester Configuration

This is the comfiguration for keywords suggester i.e. "autocompletion".

It's possible to use either a single suggester or an aggregated one. In either case, if you customize the sample settings below, there has to be a corresponding Elasticsearch configuration in place. Please see the custom Elasticsearch adapter JSON configuration files for examples.

__About fields and values:__

| Key                     |  Supported values   |                                                  Explanation |
| ----------------------- | :-----------------: | -----------------------------------------------------------: |
| analyzer                |          *          | Applies only to completion type. Please see [ES docs](https://www.elastic.co/guide/en/elasticsearch/reference/2.4/search-suggesters-completion.html). |
| confidence              |          *          | Applies only to phrase type. Please see [ES docs]|
| type           | *phrase,completion* | Suggester type. [See ES docs](https://www.elastic.co/guide/en/elasticsearch/reference/2.2/search-suggesters.html). |
| field_name               |          *          |                            The name of the suggestion field. |
| gram_size                |          *          | Applies only to phrase type. Please see [ES docs.](https://www.elastic.co/guide/en/elasticsearch/reference/2.2/search-suggesters-phrase.html) |
| max_errors               |          *          | Applies only to phrase type. Please see [ES docs](https://www.elastic.co/guide/en/elasticsearch/reference/2.2/search-suggesters-phrase.html). |
| number_of_suggestions     |          *          |                        Maximum number of suggestion to show. | (https://www.elastic.co/guide/en/elasticsearch/reference/2.2/search-suggesters-phrase.html). |
| pre_highlight_tag |          *          |  Please see [ES docs](https://www.elastic.co/guide/en/elasticsearch/reference/2.2/search-suggesters-phrase.html). |
| post_highlight_tag |          *          |  Please see [ES docs](https://www.elastic.co/guide/en/elasticsearch/reference/2.2/search-suggesters-phrase.html). |
| real_word_error_likelihood |          *          | Applies only to phrase type. Please see [ES docs](https://www.elastic.co/guide/en/elasticsearch/reference/2.2/search-suggesters-phrase.html). |


Default configuration for use with custom adapter and standalone Elasticsearch server is provided. If you don't want to use those (loosing much of the functionalities), please use the configuration below. This uses the standard suggestion mapping.


```
[
	{
		"type": "phrase",
		"field_name": "keywordSearch_$_language_id_$",
		"number_of_suggestions":  5,
		"confidence": "0.1f",
		"gram_size": "2",
		"max_errors": "2.0f",
		"real_word_error_likelihood": "0.95f"
	}
]	
```

### Search Types  Configuration

This configuration defines the asset types to search for. Default configuration is provided.

__Fields and values:__

| Key            | Supported values |                                            Explanation |
| -------------- | :--------------: | -----------------------------------------------------: |
| key            |        *         | This is used as a parameter key (what you see in URL). |
| entry_class_name |        *         | The class name to search for in "entryClassName" field |

## Facets Configuration

This configuration defines the facets aggregated and available on the secondary filter menu on the UI. Default configuration is provided. You can add there any indexed field.

__Fields and values:__

| Key           | Supported values |                                                  Explanation |
| ------------- | :--------------: | -----------------------------------------------------------: |
| param_name     |        *         |                         Parameter key (what you see in URL). |
| field_name     |        *         |                                      The indexed field name. |
| translator_name     |        *         |                                      Facet translator identifier. See [ FacetTranslator API](https://github.com/peerkar/liferay-gsearch/blob/master/gsearch-core-api/src/main/java/fi/soveltia/liferay/gsearch/core/api/facet/FacetTranslator.java) |
| allow_multiple_values     |        *         |  Can multiple values be selected. |
| multi_value_operator     |        or\|and         |  Query operator for multiple values. |
| filter_mode     |        pre\|post         |  Use pre or [post filtering](https://www.elastic.co/guide/en/elasticsearch/reference/current/search-request-post-filter.html).|
| icon          |        *         |                    Path to icon (not currently implemented). |
| aggregations  |                  | Here you can aggregate values into a single type shown in the UI. See the default configuration as an example how you can aggregate multiple image formats to just one visible facet value "Image" |

## Sortfields Sample Configuration

Sort fields. Default configuration is provided. You can add there any indexed and sortable field. Translations need to be added to gsearch-core-api module localization file.

__About fields and values:__

| Key       | Supported values |                                                  Explanation |
| --------- | :--------------: | -----------------------------------------------------------: |
| key       |                  | Parameter key (what you see in URL). Used also for translation. |
| field_name |        *         |                            The name of the suggestion field. |
| field_type |       0-10       | Sort field type. Please see [Sort.java](https://github.com/liferay/liferay-portal/blob/master/portal-kernel/src/com/liferay/portal/kernel/search/Sort.java) for the available values. |
| default   |   true, false    |                               Is this the default sort field |

## Query Configuration

This defines the way a query from Liferay to Elasticsearch is being built. 
You can have there just a single query or construct it of many clauses. The supported types ("query_type") at the moment are query_string, match, multi_match, term, wildcard, more_like_this, decay_function_score and field_value_factor_function_score. See implemented query types [here](https://github.com/peerkar/liferay-gsearch/tree/master/gsearch-core-impl/src/main/java/fi/soveltia/liferay/gsearch/core/impl/query/clause)

A single clause has four block:
 * description: Just a description or notes for editors, not visible elsewhere.
 * enabled: A convenience on/off switch so that you can easily disable certain clauses.
 * conditions: An array of conditions for the clause. If conditions are not met, the clause is not applied.
 * clauses: An array of clauses

__A Simple example clause:__

```
{
	"description": "A sample, required (occur=match), phrase match clause targeted to title field and its localized version.",
	"enabled": true,
	"conditions": [],
	"clauses": [
               {
                        "query_type": "match",
                        "occur": "must",
                        "query_configuration": {
                                "boost": "1",
                                "field_name": "title",
                                "localized": true,
                                "query": "$_keywords",
                                "type": "phrase"
                        }
                }
	]
}
```


__A complex clause example:__

```
{
	"description": "Example of conditions stacking. If keywords match 'boostme' or 'boostyou' AND (see occur) user belongs to Audience Targeting segment id 123456, contents having all the words of  'raise me up' in title field get a boost by 10.",
	"enabled": true,
	"conditions": [
		{
			"handler_name": "keyword_match",
			"occur": "must",
			"handler_parameters": {
				"keyword_splitter_regexp": "[ ,]+",
				"match_type": "full_word",
				"match_occur": "should",
				"match_words": [
					"boostme",
					"boostyou"
				]
			}
		},
                {
                        "handler_name": "audience_targeting_user_segments",
                        "occur": "must",
                        "handler_parameters": {
	                        "user_segment_ids": [
	                                123456
	                        ]
                        }
                }
	],
	"clauses": [
		{
			"query_type": "match",
			"occur": "should",
			"query_configuration": {
				"boost": "10",
				"field_name": "title",
				"operator": "and",
				"query": "raise me up"
			}
		}
	]
}
```


The query configuration parameters are almost 1-1 mapped to standard Elasticsearch configuration parameters. For supported query types and details about parameters please see the query builder classes source code at https://github.com/peerkar/liferay-gsearch/tree/master/gsearch-core-impl/src/main/java/fi/soveltia/liferay/gsearch/core/impl/query/clause and Elasticsearch query DSL documentation at https://www.elastic.co/guide/en/elasticsearch/reference/6.1/query-dsl.html.

## More Like This Portlet Configuration

This portlet has to be put onto same page as an Asset Publisher, preferably the configured view page for the GSearch application. When a single content is show in the Asset Publisher, it shows a list related content based on the portlet configuration.

Configuration is made from the portlet instance's configuration. Default configuration is provided. Below a sample:

__Document UID Resolving Clause:__

```
[
	{
		"description": "Get document matching UID.",
		"conditions": [],
		"clauses": [
			{
				"query_type": "query_string",
				"occur": "must",
				"query_configuration": {
					"fields": [
						{
							"field_name": "entryClassName",
							"localized": false,
						}
					],
					"query": "$_keywords_$",
				}
			}
		]
	}
]
```

__More Like This Query Clauses:__

```
[
	{
		"description": "MLT query.",
		"conditions": [],
		"clauses": [
			{
				"query_type": "more_like_this",
				"occur": "must",
				"query_configuration": {
					"boost": 1,
					"fields": [
						{
							"field_name": "title",
							"localized": true
						},
						{
							"field_name": "content",
							"localized": false
						},
						{
							"field_name": "assetTagNames.raw",
							"localized": false
						}
					],
					"include" : false,
					"max_doc_freq" : 100,
					"max_query_terms" : 25,
					"max_word_length" : 0,
					"min_doc_freq" : 4,
					"min_term_freq" : 3,
					"min_word_length" : 0,
					"minimum_should_match" : "30%",
					"stop_words" : []
				}
			}
		]
	},
	{
		"description": "Boost documents having tag 'official'.",
		"conditions": [],
		"clauses": [
			{
				"query_type": "term",
				"occur": "should",
				"query_configuration": {
					"boost": "15",
					"field_name": "assetTagNames.raw",
					"query": "official"
				}
			}
		]
	}
]
```

__Classnames to search__
```
[
	"com.liferay.journal.model.JournalArticle", 
	"com.liferay.document.library.kernel.model.DLFileEntry",
	"com.liferay.message.boards.kernel.model.MBMessage",
	"com.liferay.blogs.model.BlogsEntry",
	"com.liferay.wiki.model.WikiPage"
]
```

 
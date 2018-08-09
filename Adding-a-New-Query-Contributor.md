With [QueryContributor](https://github.com/peerkar/liferay-gsearch/blob/master/gsearch-core-api/src/main/java/fi/soveltia/liferay/gsearch/core/api/query/contributor/QueryContributor.java) interface you can add your custom clauses to the search query to customize and improve search relevancy. This concept is analogous to Google "signals.

Steps to create a new contributor:

1. Create a new module
2. Create a service component implementing [QueryContributor](https://github.com/peerkar/liferay-gsearch/blob/master/gsearch-core-api/src/main/java/fi/soveltia/liferay/gsearch/core/api/query/contributor/QueryContributor.java) interface. S
3. Deploy the module and refresh the *core-impl* bundle in case of problems

See sample in [iferay GSearch Audience Targeting Query Contributor](https://github.com/peerkar/liferay-gsearch/tree/master/gsearch-query-contributor-audience-targeting).

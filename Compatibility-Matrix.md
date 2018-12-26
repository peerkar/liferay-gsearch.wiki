# Recommended Module Versions by Portal Version

Below is the list of recommended module versions by portal version.

If you are wondering what all those modules are, check the [modules](https://github.com/peerkar/liferay-gsearch/wiki/Project-Modules) page.

Download the module binaries from [here](https://github.com/peerkar/liferay-gsearch/tree/master/binaries) where they are organized by portal version and fixpack / service pack.

You can use the application with embedded Elasticsearch and without the custom Elasticsearch adapter but with limited feature set only. Keyword suggestions, field level query configuration, Query String query full support and Function Score queries, used for example for geolocation queries, only work with standalone Elasticsearch server and custom adapter.

## 7.1

* Tested against DXP GA1 (Fixpacks 0, 2)

### Mandatory Modules

| Module | Recommended Version |
| ---- | ---- |
| gsearch-core-api     | 5.0.0     |
| gsearch-core-impl    | 5.0.0     |
| gsearch-query-api     | 3.1.0     |
| gsearch-web     | 3.0.3     |

### Optional Modules

| Module | Recommended Version | Notes |
| ---- | ---- | ---- |
| com.liferay.portal.search.elasticsearch6.impl-GSEARCH-PATCHED.jar    |  2.0.6    | For DXP fixpack 2, please use the version 2.0.15 in the binaries folder |
| gsearch-highlight-result-item-by-tag    |  4.0.1    | |
| gsearch-geolocation | 1.1.0 | |
| gsearch-mini-web     | 4.0.0     | |
| gsearch-more-like-this     | 1.0.0     | |
| gsearch-audience-targeting    |  1.0.0    | |

Notice that you __need to install a standalone Elasticsearch 6 server__ to use the custom adapter. That's because of the analyzer settings using stemmer filters which are not available in the embedded server.

For the geolocation querycontributor you need and API key from http://ipstack.com. Configure in the System Settings.

## 7.0

The absolute minimum portal version requirement for this application is either Liferay DXP 7.0 SP5 or Liferay 7.0 CE GA6. 

Application has been tested succesfully with:
 
* 7.0 CE GA6 
* 7.0 CE GA7
* 7.0 DXP SP5
* 7.0 DXP SP6
* 7.0 DXP SP7
* 7.0 DXP SP8

### Mandatory Modules

| Module | Minimum Version |
| ---- | ---- |
| gsearch-core-api     | 2.1.1     |
| gsearch-core-impl    | 2.1.1     |
| gsearch-query-api     | 2.1.0     |
| gsearch-web     | 2.1.1     |

### Optional Modules

| Module | Minimum Version | Notes |
| ---- | ---- | ---- |
| Custom Elasticsearch Adapter    | GSEARCH-PATCHED-2.1.24    | |
| gsearch-highlight-result-item-by-tag    |  2.1.0    | |
| gsearch-indexer-postprocessor    |  2.1.0    | |
| gsearch-mini-web     | 2.1.0     | |
| gsearch-query-contributor-audience-targeting | 2.1.0 | DXP only |
| gsearch-query-contributor-geolocation | 2.1.0 | |
| gsearch-test-theme | 1.0.0 | |
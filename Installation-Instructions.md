## Note on Updating / Upgrading

Whenever updating the modules, please __remove the old ones  before deploying the new ones__.

## Step 1 - Install Application Modules

Find out the compatible module versions in [compatibility matrix](https://github.com/peerkar/liferay-gsearch/wiki/Compatibility-Matrix).

Download the following __mandatory__ jars for your portal version from [binaries folder](https://github.com/peerkar/liferay-gsearch/tree/master/binaries) and deploy:

* fi.soveltia.liferay.gsearch.core-api-VERSION.jar
* fi.soveltia.liferay.gsearch.core-impl-VERSION.jar
* fi.soveltia.liferay.gsearch.query-VERSION.jar
* fi.soveltia.liferay.gsearch.web-VERSION.jar

After installing the easiest way to check that modules have been properly installed is to use Gogo shell. For example: 

```
> telnet localhost 11311
> lb -s gsearh

```

Check that status of all the modules is active.

## Step 2 - Install Standalone Elasticsearch server 

https://dev.liferay.com/en/discover/deployment/-/knowledge_base/7-0/installing-elasticsearch

## Step 3 - Install Custom Elasticsearch Adapter

You can use the application with embedded Elasticsearch and without the custom Elasticsearch adapter but with limited feature set only. Keyword suggestions, field level query configuration, Query String query full support and Function Score queries, used for example for geolocation queries, only work with standalone Elasticsearch server and custom adapter.

### 7.1

Download following jar from [binaries folder](https://github.com/peerkar/liferay-gsearch/tree/master/binaries/) and deploy:

* com.liferay.portal.search.elasticsearch6.GSEARCH-PATCHED-IMPL.jar

Notice that you __have to__ install a standalone Elasticsearch 6 server to use the custom adapter. That's because of the analyzer settings, using stemmer filters which are not available in the embedded server.

### 7.0

Using custom adapter is not mandatory but if you want to use the query suggestions and have a full control over query building and relevancy, you need to install this.

Download following jar from [archive folder](https://github.com/peerkar/liferay-gsearch/tree/master/binaries/7.0) and deploy:

* com.liferay.portal.search.elasticsearch-VERSION-GSEARCH-PATCHED.jar

Check from Gogo shell that the adapters was deployed properly. Please note that custom adapter should disable (stop) the default adapter. It the default adapter stays active, you have to stop or uninstall it. There might errors in the log when the custom adapter tries to shut down the default adapter.

```
> telnet localhost 11311
> lb -s gsear

```

If you get errors in log and search doesn't work, please restart portal so that the new adapter loads correctly.

## Step 4 - Configuration

Default, example configurations will be done automatically but to use features like geolocation, some values like Google Maps API key are needed. Check configurations in Control Panel -> Configuration -> System Settings -> Gsearch.

## Step 4 - View page

Create a page and put there an Asset Publisher portlet to show any contents that are not bound to any layout (page). By default this pages' friendlyUrl should be "/viewasset". Typically, you would configure this page to be hidden from navigation menu. 

## Step 5 - Reindex

If you were transitioning from embedded Elasticsearch server to standalone server or are using the custom Elasticsearch adapter, you have to reindex search indexes from Control panel -> Server Administration. 

To be sure that index type mappings have been refreshed please aldo restart the portal and Elasticsearch server and you are ready to go.

## Enabling Audience Targeting Integration

Download a compatible jar version from [binaries folder](https://github.com/peerkar/liferay-gsearch/tree/master/binaries) and deploy:

* fi.soveltia.liferay.gsearch.audience.targeting-VERSION.jar

After the module has been installed, enable segmented content boosting in Control Panel -> Configuration -> System Settings -> GSearch -> Audience Targeting 

With this feature you can boost results falling into current user's user segments. Boost factor can be adjusted in the configuration. Create test segments and contents having those segments and play with the boost to see, how it affects hits relevancy.

Another feature this module provides is the Audience Targeting integration to clause conditions. See an example in GSearch clauses configuration.

## Enabling Geolocation Query Contributor

Download a compatible jar version from [binaries folder](https://github.com/peerkar/liferay-gsearch/tree/master/binaries) and deploy:

* fi.soveltia.liferay.gsearch.query.geolocation-VERSION.jar

After the module has been installed, please enable and tune modules in Control Panel -> Configuration -> System Settings -> GSearch -> Geolocation.

With this feature you can boost results geographically closer to you and show results on Google Maps.

Note that to make this really work to you, you should reindex all with some geodata. The indexer postprocessor allows setting a static IP for that. 

## Enabling Highlighting Result Items by Tag

Download a compatible jar version from [binaries folder](https://github.com/peerkar/liferay-gsearch/tree/master/binaries) and deploy:

* fi.soveltia.liferay.gsearch.highlightresultitembytag-VERSION.jar

After the module has been installed, please See the configuration -> Configuration -> System Settings -> Other -> GSearch Highlight Result Item by Tag.

With this feature you can highlight items on the result list if they are match your criteria. This example implementation highlights items if they are having the configured tag.

Please note that this feature is not the same as result text highlighter, highlighting the keywords from result description. That feature is there out of the box.
## Note on Updating / Upgrading

Whenever updating the modules, please __remove the old ones  before deploying the new ones__.

Also, please check the configuration file for changes. You can find a default configuration file for the application version [here](https://github.com/peerkar/liferay-gsearch/tree/master/binaries/core-config).

## Step 1 - Install Application Modules

Find out the compatible module versions in [compatibility matrix](https://github.com/peerkar/liferay-gsearch/wiki/Compatibility-Matrix).

Download following jars from [latest folder](https://github.com/peerkar/liferay-gsearch/tree/master/latest) and deploy:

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

## Step 2 - Install the Custom Elasticsearch Adapter

Using custom adapter is not mandatory but if you want to use the query suggestions and have a full control over query building and relevancy, you need to install this.

### 7.1

Download following jar from [latest folder](https://github.com/peerkar/liferay-gsearch/tree/master/binaries/latest) and deploy:

* com.liferay.portal.search.elasticsearch6.impl-GSEARCH-PATCHED.jar

The current version is based on adapter implementation version 2.0.5.

Notice that you __have to__ install a standalone Elasticsearch 6 server to use the custom adapter. That's because of the analyzer settings, using stemmer filters which are not available in the embedded server.

### 7.0

Using custom adapter is not mandatory but if you want to use the query suggestions and have a full control over query building and relevancy, you need to install this.

Download following jar from [archive folder](https://github.com/peerkar/liferay-gsearch/tree/master/binaries/archive) and deploy:

* com.liferay.portal.search.elasticsearch-VERSION-GSEARCH-PATCHED.jar

Check from Gogo shell that the adapters was deployed properly. Please note that custom adapter should disable (stop) the default adapter. It the default adapter stays active, you have to stop or uninstall it. There might errors in the log when the custom adapter tries to shut down the default adapter.

```
> telnet localhost 11311
> lb -s gsear

```

If you get errors in log and search doesn't work, please restart portal so that the new adapter loads correctly.

## Step 3 - Configuration

After succesfully deploying the modules, GSearch portlet has to be configured. Otherwise it doesn't work.

The easy and fast way to get this to work is to download the default configuration file for your core API module version **fi.soveltia.liferay.gsearch.core.configuration.GSearchCoreconfig** from [here](https://github.com/peerkar/liferay-gsearch/tree/master/binaries/core-config/) and copy it to Liferay\_home\_folder/osgi/configs/

Application configuration can be found in Control Panel -> Configuration -> System Settings -> Other -> Gsearch Configuration.

There's then just a couple more thing to do:

Create a page and put there an Asset Publisher portlet to show any contents that are not bound to any layout (page). By default this pages' friendlyUrl should be "/viewasset". Typically, you would configure this page to be hidden from navigation menu. You can change this in Control Panel -> Configuration -> System Settings -> Other -> Gsearch Core.

## Step 5 - Reindex

If you were transitioning from embedded Elasticsearch server to standalone server or are using the custom Elasticsearch adapter, you have to reindex search indexes from Control panel -> Server Administration. 

To be sure that index type mappings have been refreshed please aldo restart the portal and Elasticsearch server and you are ready to go.

## Enabling Audience Targeting Query Contributor

Download a compatible jar version from [binaries folder](https://github.com/peerkar/liferay-gsearch/tree/master/binaries) and deploy:

* fi.soveltia.liferay.gsearch.query.contributor.audience.targeting-VERSION.jar

After the module has been installed, please enable that in the portlet configuration Control Panel -> Configuration -> System Settings -> Other -> GSearch Audience Targeting Query Contributor.

With this feature you can boost results falling into current user's user segments. Boost factor can be adjusted in the configuration. Create test segments and contents having those segments and play with the boost to see, how it affects hits relevancy.

## Enabling Geolocation Query Contributor

Download a compatible jar version from [binaries folder](https://github.com/peerkar/liferay-gsearch/tree/master/binaries) and deploy:

* fi.soveltia.liferay.gsearch.query.contributor.geolocation-VERSION.jar
* fi.soveltia.liferay.gsearch.indexer.postprocessor-VERSION.jar

After the module has been installed, please enable and tune modules in Control Panel -> Configuration -> System Settings -> Other -> GSearch Geolocation Query Contributor and Control Panel -> Configuration -> System Settings -> Other -> GSearch Indexer Post Processor

With this feature you can boost results geographically closer to you. 

Note that to make this really work to you, you should reindex all with some geodata. The indexer postprocessor allows setting a static IP for that. 

## Enabling Highlighting Result Items by Tag

Download a compatible jar version from [binaries folder](https://github.com/peerkar/liferay-gsearch/tree/master/binaries) and deploy:

* fi.soveltia.liferay.gsearch.highlightresultitembytag-VERSION.jar

After the module has been installed, please See the configuration -> Configuration -> System Settings -> Other -> GSearch Highlight Result Item by Tag.

With this feature you can highlight items on the result list if they are match your criteria. This example implementation highlights items if they are having the configured tag.

Please note that this feature is not the same as result text highlighter, highlighting the keywords from result description. That feature is there out of the box.
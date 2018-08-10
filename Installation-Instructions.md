## Updating Note

Whenever updating the modules, please __remove the old ones  before deploying the new ones__. API is evolving so there might be compatibility issues with using the old ones with the new ones.

The binaries in the binaries/latest folder should always be compatible with each other.

Also, please check the configuration file for changes. Preferably put the sample configuration file in the [latest folder](https://github.com/peerkar/liferay-gsearch/tree/master/binaries/latest/) to the osgi/configs folder.

## Step 1 - Install Application Modules

Find out the compatible module versions in [Compatibility Matrix](https://github.com/peerkar/liferay-gsearch/wiki/Compatibility-Matrix).

Download following jars from [latest folder](https://github.com/peerkar/liferay-gsearch/tree/master/latest) and deploy:

* fi.soveltia.liferay.gsearch.core-api-VERSION.jar
* fi.soveltia.liferay.gsearch.core-impl-VERSION.jar
* fi.soveltia.liferay.gsearch.query-VERSION.jar
* fi.soveltia.liferay.gsearch.web-VERSION.jar

After installing the easiest way to check that modules have been properly installed, is to use Gogo shell. For example: 

```
> telnet localhost 11311
> lb -s gsearh

```

Check that status of all the modules is active.

## Step 2 - Install the Custom Elasticsearch Adapter <a name="Installation_2"></a>

This is not mandatory but if you want to have all the features and configurability there, then use this one and use a standalone Elasticsearch server. 

Download following jar from [latest folder](https://github.com/peerkar/liferay-gsearch/tree/master/binaries/latest) and deploy:

* com.liferay.portal.search.elasticsearch-VERSION-GSEARCH-PATCHED.jar

The VERSION depends on the fixpack or GA level you are running the Liferay on. Two versions are currently available: one basing on default Elasticsearch adapter version 2.1.13 and the other basing on 2.1.24. Fixpack 39 runs only on the newer one.

Please see again from Gogo shell that it's deployed properly. Please note that custom adapter should disable (stop) the default adapter.

```
> telnet localhost 11311
> lb -s gsear

```

 If you get errors in log and search doesn't work, please restart portal so that new adapter loads correctly.


## Step 3 - Configuration

After succesfully deploying the modules portlet has to be configured. Otherwise it doesn't work.

Portlet configuration can be found in Control Panel -> Configuration -> System Settings -> Other -> Gsearch Configuration.

The easy and fast way to get this to work is to download the default configuration file **fi.soveltia.liferay.gsearch.core.configuration.GSearchCoreconfig** from [latest folder](https://github.com/peerkar/liferay-gsearch/tree/master/binaries/latest/) and copy it to Liferay\_home\_folder/osgi/configs/

There's then just a couple more thing to do:

1. Create a page and put there an Asset Publisher portlet to show any contents that are not bound to any layout (page). By default this pages' friendlyUrl should be "/viewasset". Typically, you would configure this page to be hidden from navigation menu.
2. In the portlet configuration, in Control Panel -> Configuration -> System Settings -> Other -> Gsearch Core, point "Asset Publisher page friendly URL" to the friendly of of the page you just created.
3. Configure the portlet in Control Panel -> Configuration -> System Settings -> Other -> GSearch  Portlet.


You can find the sample configurations in the end of this documentation. 

## Step 5 - Reindex

If you were transitioning from embedded Elasticsearch server to standalone server, please reindex search indexes from Control panel -> Server Administration. 

To be sure that index type mappings have been refreshed please aldo restart the portal and Elasticsearch server and you are ready to go.

## Enabling Audience Targeting Query Contributor <a name="Audience_Targeting_Contributor"></a>

Download the following jar from [latest folder](https://github.com/peerkar/liferay-gsearch/tree/master/binaries/latest) and deploy:

* fi.soveltia.liferay.gsearch.query.contributor.audience.targeting-VERSION.jar

After the module has been installed, please enable that in the portlet configuration Control Panel -> Configuration -> System Settings -> Other -> GSearch Audience Targeting Query Contributor.

With this feature you can boost results falling into current user's user segments. Boost factor can be adjusted in the configuration. Create test segments and contents having those segments and play with the boost to see, how it affects hits relevancy.

## Enabling Geolocation Query Contributor <a name="Geolocation_Contributor"></a>

Download the following jar from [latest folder](https://github.com/peerkar/liferay-gsearch/tree/master/binaries/latest) and deploy:

* fi.soveltia.liferay.gsearch.query.contributor.geolocation-VERSION.jar
* fi.soveltia.liferay.gsearch.indexer.postprocessor-VERSION.jar

After the module has been installed, please enable and tune modules in Control Panel -> Configuration -> System Settings -> Other -> GSearch Geolocation Query Contributor and Control Panel -> Configuration -> System Settings -> Other -> GSearch Indexer Post Processor

With this feature you can boost results geographically closer to you. 

Note that to make this really work to you, you should reindex all with some geodata. The indexer postprocessor allows setting a static IP for that. 

## Enabling Highlighting Result Items by Tag <a name="Result_Item_Highlighter"></a>

Download the following jar from [latest folder](https://github.com/peerkar/liferay-gsearch/tree/master/binaries/latest) and deploy:

* fi.soveltia.liferay.gsearch.highlightresultitembytag-VERSION.jar

After the module has been installed, please See the configuration -> Configuration -> System Settings -> Other -> GSearch Highlight Result Item by Tag.

With this feature you can highlight items on the result list if they are match your criteria. This example implementation highlights items if they are having the configured tag.

Please note that this feature is not the same as result text highlighter, highlighting the keywords from result description. That feature is there out of the box.
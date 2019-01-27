Liferay GSearch is developed on commercial Liferay DXP versions but works on recent CE versions without the custom Elasticsearch adapter. 

You can find the binary distributions by portal version in [binaries folder](https://github.com/peerkar/liferay-gsearch/tree/master/binaries). Available versions have a custom Elasticsearch adapter provided. In each folder there's a README file about the compatibility.

This application has not been tested with all 7.0 and 7.1 portal versions but incompatibilities are mostly caused by breaking changes in Elasticsearch adapter or Liferay search API introduced in Liferay fixpacks. 

If you'd like to use the custom adapter on CE versions, you might have to create your own adapter build. You can find the source code in my Liferay Portal fork at https://github.com/peerkar/liferay-portal. Select a respective GSearch branch and navigate to modules/apps/portal-search-elasticsearch6. If you are interested in porting/maintaining the adapter for CE, please ping me.


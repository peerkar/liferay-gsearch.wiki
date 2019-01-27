Liferay GSearch is developed on commercial Liferay DXP versions. You can find the binary distributions by portal version in [binaries folder](https://github.com/peerkar/liferay-gsearch/tree/master/binaries). Available versions have a custom Elasticsearch adapter provided. In each folder there's a README file about the compatibility.

Application has not been tested with all 7.0 and 7.1 portal versions. Incompatibilities are mostly caused by breaking changes of Elasticsearch adapter or Liferay search API in fix packs. With standard adapter, the application works on recent 7.0 and 7.1 CE versions and might also work with older DXP versions.

If you plan and want to use the custom adapter on CE versions, you might have to create your own adapter build. You can find the source code in my Liferay Portal fork at https://github.com/peerkar/liferay-portal. Select a respective GSearch branch and navigate to modules/apps/portal-search-elasticsearch6. If you are interested in porting/maintaining the adapter for CE, please ping me.


You can find the available versions by portal version in [binaries folder](https://github.com/peerkar/liferay-gsearch/tree/master/binaries). Available versions have a custom Elasticsearch adapter provided.

Without the custom Elasticsearch adapter, the application works on most recent 7.0 and 7.1 CE versions. It might also work with older DXP versions than those provided

If you plan and want to use the custom adapter on CE versions, you might have to customize the adapter more. You can find the custom adapter source code in my Liferay Portal fork at https://github.com/peerkar/liferay-portal. Select a respective GSearch branch and navigate to modules/apps/portal-search-elasticsearch6.

If you are wondering what all those modules are, see the README files in respective module folders.
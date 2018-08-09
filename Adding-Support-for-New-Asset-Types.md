By default the Liferay GSearch supports the following asset types:

* Web Content
* File Entry
* Blogs Entry
* Wiki Page
 
Additionally there is a sample for supporting a non Liferay asset type. This means practically an Elasticsearch indexed document which is not a Liferay asset. With this feature you can introduce external documents in your Liferay search results.

To add support for a new asset type:

1. Create a new module
1. Create a service component implementing [ResultItemBuilder](https://github.com/peerkar/liferay-gsearch/blob/master/gsearch-core-api/src/main/java/fi/soveltia/liferay/gsearch/core/api/results/item/ResultItemBuilder.java) interface (see samples in *core-impl* module)
1. Add two asset type localizations for selection menu and result view in gsearch-core-impl/resources/Language.properties.
1. Add your new type to the asset type selection menu in the Configuration. For example:

```
[
    {
        "key": "my-new-asset-type",
        "entryClassName": "com.example.model.MyNewAssetType"
    },
    {
        "key": "web-content",
        "entryClassName": "com.liferay.journal.model.JournalArticle"
    },
    {
        "key": "web-content",
        "entryClassName": "com.liferay.journal.model.JournalArticle"
    },
    ...
]
```
5. Deploy the module and refresh the core-impl bundle in case of problems
With [ResultItemProcessor](https://github.com/peerkar/liferay-gsearch/blob/master/gsearch-core-api/src/main/java/fi/soveltia/liferay/gsearch/core/api/results/item/processor/ResultItemProcessor.java) interface it's possible to manipulate the result item to be sent to the user interface. It can be used for example for setting new properties to the result items.

1. Create a new module
2. Create a service component implementing ResultItemProcessor interface. See the gsearch-hightlight-result-item-by-tag module for example.
3. Deploy the module and refresh the core-impl bundle in case of problems
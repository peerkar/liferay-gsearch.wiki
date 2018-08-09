With [ResultItemProcessor](https://github.com/peerkar/liferay-gsearch/blob/master/gsearch-core-api/src/main/java/fi/soveltia/liferay/gsearch/core/api/results/item/processor/ResultItemProcessor.java) it is   possible to post process or manipulate the result item to be sent to the user interface. For example, you could add your custom properties to the results items, to be shown in the user interface.

To create a new ResultItemProcessor:

1. Create a new module
2. Create a service component implementing [ResultItemProcessor](https://github.com/peerkar/liferay-gsearch/blob/master/gsearch-core-api/src/main/java/fi/soveltia/liferay/gsearch/core/api/results/item/processor/ResultItemProcessor.java) interface. (See example in [Item highlighter](https://github.com/peerkar/liferay-gsearch/tree/master/gsearch-highlight-result-item-by-tag).
3. Deploy the module and refresh the *core-impl* bundle in case of problems
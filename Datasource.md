A Datasource is a set of information related to the activities performed into a specific website/app/social network.
These information can be retrieved by anyone and must be GDPR compliant and usually are returned as a zip file containing a set of files JSON, CSV, HTML, TEXT or other extensions.

Every datasource has a unique code (e.g. Facebook code is "FACEBOOK") and an enumeration of file codes: each file code is a RegEx that matches a corresponding file contained into the zip file.
Here an example:
```ts
export enum FileCodeFacebook {
    ADS_INTERACTED_WITH = 'ads_information/advertisers_you\'ve_interacted_with.json',
    ADS_USING_YOUR_ACTIVITY = 'ads_information/advertisers_using_your_activity_or_information.json',
    MESSAGE_CONVERSATION = `messages/inbox/(.*)/message_1.json`,
    ...
}
```
All datasources' codes can be found under [descriptor.enum.ts](https://github.com/humandataincome/hudi-packages-connectors/blob/master/src/descriptor/descriptor.enum.ts) file.

## Models
Datasources' models are the final endpoints of the library: the interfaces represents and standardizes the information contained into datasources' files.

### Datasources models
* [Amazon](https://github.com/humandataincome/hudi-packages-connectors/blob/master/src/source/amazon/model.amazon.ts)
* [Facebook](https://github.com/humandataincome/hudi-packages-connectors/blob/master/src/source/facebook/model.facebook.ts)
* [Google](https://github.com/humandataincome/hudi-packages-connectors/blob/master/src/source/google/model.google.ts)
* [Instagram](https://github.com/humandataincome/hudi-packages-connectors/blob/master/src/source/instagram/model.instagram.ts)
* [LinkedIn](https://github.com/humandataincome/hudi-packages-connectors/blob/master/src/source/linkedin/model.linkedin.ts)
* [Netflix](https://github.com/humandataincome/hudi-packages-connectors/blob/master/src/source/netflix/model.netflix.ts)
* [Reddit](https://github.com/humandataincome/hudi-packages-connectors/blob/master/src/source/reddit/model.reddit.ts)
* [Shopify](https://github.com/humandataincome/hudi-packages-connectors/blob/master/src/source/shopify/model.shopify.ts)
* [TikTok](https://github.com/humandataincome/hudi-packages-connectors/blob/master/src/source/tiktok/model.tiktok.ts)
* [Twitter](https://github.com/humandataincome/hudi-packages-connectors/blob/master/src/source/twitter/model.twitter.ts)

### Aggregators models
* [Processor](https://github.com/humandataincome/hudi-packages-connectors/blob/master/src/utils/processor/processor.aggregator.model.ts)
## Introduction
A Datasource is a set of information related to the activities performed into a specific website/app/social network.
These information can be retrieved by anyone and must be GDPR compliant and usually are returned as a zip file containing a set of files JSON, CSV, HTML, TEXT or other extensions.

***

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

***

## Models
Datasources' models are the final endpoints of the library: the interfaces represents and standardizes the information contained into datasources' files.

Each Datasource has an **Aggregator Interface** inside the model that contains all the most relevant information of the datasource itself and build by its own Processors through the Service's parsing functions.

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

***

## Services
Each datasource has is own **Service** (e.g [AmazonService](https://github.com/humandataincome/hudi-packages-connectors/blob/master/src/source/amazon/service.amazon.ts)) that is a set of parsing functions necessary to elaborate a model from the row data from datasources' files.

```ts
import {ServiceInstagram} from '@humandataincome/connectors';

//fileBuffer is the file 'account_information/personal_information.json' into the Instagram data source, as Uint8Array
let result = await ServiceInstagram.parsePersonalInformation(fileBuffer);
```

***

## Processors
Each datasource has is own **Processor** (e.g [ProcessorFacebook](https://github.com/humandataincome/hudi-packages-connectors/blob/master/src/source/facebook/processor.facebook.ts) that is used to build the **Aggregator Interface** inside the model.
Each Processor expose a function to initialize the model, one to build the initialized model from a zip file and one function to build the model from a single file (most likely contained into another zip file).
```ts
import {ProcessorInstagram} from '@humandataincome/connectors';

let aggregator = await ProcessorInstagram.zipAggregatorBuilder(zipFile, {
    timeIntervalDays: 180,
    throwExceptions: false,
});
```

***

## Descriptor JSON
The file [descriptor.json](https://github.com/humandataincome/hudi-packages-connectors/blob/master/src/descriptor/descriptor.json) is composed by two different sections: 
1. The first one is the list of retrieving procedures steps for each Datasource, a single procedure can be described in multiple languages and for multiple platforms (mobile or desktop).

2. The second one is the description of each single datasource file given its unique code. Here an exemple:
```
{
   "sourceCode": "INSTAGRAM",
   "fileDescriptions": [
      {
         "languageCode": "EN",
         "filesDescription": [
            {
               "fileCode": "ACCOUNT_INFO",
               "fileContent": "Country code, first and last login date"
            }
            {
               "fileCode": "ADS_USING_YOUR_INFO",
               "fileContent": "Advertisers that are using your instagram information"
            },
            {
               "fileCode": "ACCOUNT_NOT_INTERESTED",
               "fileContent": "Accounts you are not interested in"
            },
            {
               "fileCode": "ADS_CLICKED",
               "fileContent": "Advertisers you have clicked on"
            },
            ...
        ]
     }
   ]
}
 ```
The descriptor.json file is described by the [DescriptorModel](https://github.com/humandataincome/hudi-packages-connectors/blob/master/src/descriptor/descriptor.model.ts) and parsed through the [DescriptorService](https://github.com/humandataincome/hudi-packages-connectors/blob/master/src/descriptor/descriptor.service.ts).

## Descriptor Enum
The file [descriptor.enum.ts](https://github.com/humandataincome/hudi-packages-connectors/blob/master/src/descriptor/descriptor.enum.ts) contains a set of enumarations: 
1. **DataSourceCode** - list of all the mapped datasources
2. **RetrievingProcedureType** - identify a retrieving procedure type in descriptor.json
3. **FileExtensions** - identify a specific file extension 
4. **LanguageCode** - enumeration of language codes
5. **FileCode** - super type grouping all the specific datasource' files codes enumerations (e.g FileCodeInstagram)

***

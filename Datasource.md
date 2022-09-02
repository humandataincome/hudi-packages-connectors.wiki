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

## How to request your Datasource

### Instagram
You can find the guide at this link: https://help.instagram.com/181231772500920 under the section **Downloading a copy of your data on Instagram**.

Alternately, from Android and iPhone, you can find the **Request Download** under your **Settings** -> **Security** -> **Download data**. From Desktop, you can find it under **Settings** -> **Privacy and security**
-> **Data download** -> **Request download**.
Always select the **JSON** format.

### Facebook
Click on https://www.facebook.com/dyi, select Format **JSON** and Media Quality **High**, select a **Data Range** (**All time** has more information). Scroll at the end of the page and click on the blue button **Request a download**.

### Amazon
Go to https://www.amazon.com/hz/privacy-central/data-requests/preview.html, select **Request All Your Data** from the drop-down menu and then **Submit Request**. Check your email address, find the last Amazon's email and click on **Confirm Data Request**.

### Netflix
Go into one of your account' profiles, click on your account's icon in the top-right corner of the window, click on **Account**, then click **Download your personal data** under Settings paragraph and finish clicking the red button **Send request**.

### Google
You can find the guide at this link: https://takeout.google.com/.

### LinkedIn
From Computer: Click on your icon, click on **Settings and Profile**, **Data privacy**, **Get a copy of your data** and Download the larger Archive.

### Shopify
You can find the guide at this link: https://blog.coupler.io/how-to-export-shopify-data/.

### Twitch
Go to https://privacyportal.onetrust.com/webform/0e674578-2f0b-4638-8943-97e3c8060048/ee57cd1d-b315-4b29-90cd-4def381b86c9 and compile the form.

### Twitter
Go to https://twitter.com/settings/download_your_data.

### TikTok
Go to https://www.tiktok.com/setting and follow the procedure after clicking Download your data.

### Reddit
Go to https://www.reddit.com/settings/data-request, select GDPR and send the request.

***

## Add a new Datasource
To add a new Datasource there are few steps to follow:

1. Add a new, representative and unique DataSourceCode on [descriptor.enum](https://github.com/humandataincome/hudi-packages-connectors/blob/master/src/descriptor/descriptor.enum.ts).
2. if the Datasource can be exported, describe the procedure into the [descriptor.json](https://github.com/humandataincome/hudi-packages-connectors/blob/master/src/descriptor/descriptor.json), skip this step otherwise.
3. If the Datasource contains multiple files (e.g Zip file) add a new enumeration into [descriptor.enum](https://github.com/humandataincome/hudi-packages-connectors/blob/master/src/descriptor/descriptor.enum.ts) with a RegEx for each file of the new datasource then add the enumeration to the FileCode type, add a description for each new FileCode into [descriptor.json](https://github.com/humandataincome/hudi-packages-connectors/blob/master/src/descriptor/descriptor.json), skip this step otherwise.
4. Create a new folder under [src/source](https://github.com/humandataincome/hudi-packages-connectors/tree/master/src/source).
5. In the new folder, create a Model containing the datasource information's description.
6. In the new folder, if the datasource is contained into a set of files, a Validator and Service must be added. The Validator must have a default list of FileCodes, must extends the [ValidatorDatasource](https://github.com/humandataincome/hudi-packages-connectors/blob/master/src/utils/validator/validator.datasource.ts) class and overwrite the functions to let the FileCodes' RegEx match the files' pathnames. The Service must parse each file and map it into an interface of thr Model, must have a **parseFile** function.
Then add a new case for the new Datsource into the switch-case block of **validatorSelector** method into [ValidatorFiles](https://github.com/humandataincome/hudi-packages-connectors/blob/master/src/utils/validator/validator.files.ts), of **getFileCodeEnumFromDatasourceCode** into [DescriptorService](https://github.com/humandataincome/hudi-packages-connectors/blob/master/src/descriptor/descriptor.service.ts) and another in **findChangesIntoFiles** method into [MonitoringSource](https://github.com/humandataincome/hudi-packages-connectors/blob/master/src/utils/monitoring/monitoring.source.ts).
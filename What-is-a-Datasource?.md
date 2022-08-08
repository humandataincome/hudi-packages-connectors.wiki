A Datasource is a set of information related to the activities performed into a specific website/app/social network.
These information can be retrieved by anyone and must be GDPR compliant and usually are returned as a zip file containing a set of files JSON, CSV, HTML, TEXT or other extensions.

Every datasource has a unique code (e.g. Facebook code is "FACEBOOK") and an enumeration of file codes: each file code is a RegEx that matches a corresponding file contained into the zip file.
Here an example:
```ts
export enum FileCodeFacebook {
    ADS_INTERACTED_WITH = 'ads_information/advertisers_you\'ve_interacted_with.json',
    ADS_USING_YOUR_ACTIVITY = 'ads_information/advertisers_using_your_activity_or_information.json',
    INFO_SUBMITTED_ADS = 'ads_information/information_you\'ve_submitted_to_advertisers.json',
    APP_WEBSITES = 'apps_and_websites_off_of_facebook/apps_and_websites.json',
    ...
}
```
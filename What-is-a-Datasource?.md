A Datasource is a set of information related to the activities performed into a specific website/app/social network.
These information can be retrieved by anyone and must be GDPR compliant and usually are returned as a zip file containing a set of files JSON, CSV, HTML, TEXT or other extensions.

Every datasource has a unique code (e.g. Facebook code is "FACEBOOK") and an enumeration of file codes: each file code is a RegEx that matches a corresponding file contained into the zip file.
Here an example:
```ts
export enum FileCodeInstagram {
    PERSONAL_INFO = 'account_information/personal_information.json',
    ACCOUNT_NOT_INTERESTED = 'ads_and_content/accounts_you\'re_not_interested_in.json',
    ADS_CLICKED = 'ads_and_content/ads_clicked.json',
    ADS_USING_YOUR_INFO = 'ads_and_businesses/advertisers_using_your_activity_or_information.json',
    ADS_VIEWED = 'ads_and_content/ads_viewed.json',
    POSTS_VIEWED = 'ads_and_content/posts_viewed.json',
    ...
}
```
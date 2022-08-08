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
                        },
                        {
                            "fileCode": "PERSONAL_INFO",
                            "fileContent": "Used for technical reasons (no personal info are used). It contains your Email, phone number, username, name, gender."
                        },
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
        }
}

 ```
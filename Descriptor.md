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
## Validator Datasource
The validation of a datasource is used to filter files not valid or not wanted.

[ValidatorDatasource](https://github.com/humandataincome/hudi-packages-connectors/blob/master/src/utils/validator/validator.datasource.ts) is a class extended by each datasource validator (e.g [ValidatorAmazon](https://github.com/humandataincome/hudi-packages-connectors/blob/master/src/source/amazon/validator.amazon.ts)) and its methods overwritten to match the specific configuration of that datasource.
Each Validator has a default list of FileCode that is used to filter out unwanted files and a set of functions to validate file pathnames through RegEx.
 
***

## Validator Files
[ValidatorFiles](https://github.com/humandataincome/hudi-packages-connectors/blob/master/src/utils/validator/validator.files.ts) is a class used to validate single file as JSON or CSV, or Zip files.

The method **validateZip** takes in input a zip file as Uint8Array and an optional object that lets the user to change few settings.
Here an exemple:
```ts
const validatedZip: ValidationReturn = await ValidatorFiles.validateZip(zipFile,
    {
        permittedFileExtensions: [FileExtension.ZIP, FileExtension.JSON, FileExtension.CSV, FileExtension.HTML],
        filterDataSource: {
            dataSourceCode: DataSourceCode.GOOGLE,
            fileCodesIncluded: [
                FileCodeGoogle.ACCOUNT_INFO,
                FileCodeGoogle.SEMANTIC_LOCATION_HISTORY,
            ]
        },
        throwExceptions: true, //default is false
        maxBytesPerFile: 20e6,
        minBytesPerFile: 2e3,
        maxBytesZipFile: 30e9,
    });
````
The **validateZip** is time efficient but hungry of memory space, that's why is indicated if the zip file in input isn't very large. The method **validateZipStream** takes in input a zip file as ReadableStream and return an Observable: the zip file is streammed and validated keeping the memory usage limited to few hundreds of MegaBytes.
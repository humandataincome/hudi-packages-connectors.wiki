## Validator Datasource
The validation of a datasource is used to filter files not valid or not wanted.

[ValidatorDatasource](https://github.com/humandataincome/hudi-packages-connectors/blob/master/src/utils/validator/validator.datasource.ts) is a class extended by each datasource validator (e.g [ValidatorAmazon](https://github.com/humandataincome/hudi-packages-connectors/blob/master/src/source/amazon/validator.amazon.ts)) and its methods overwritten to match the specific configuration of that datasource.
Each Validator has a default list of FileCode that is used to filter out unwanted files and a set of functions to validate file pathnames through RegEx.
 
## Validator Files
[ValidatorFiles](https://github.com/humandataincome/hudi-packages-connectors/blob/master/src/utils/validator/validator.files.ts) is a class used to validate single file as JSON or CSV, or Zip files.

## Validator Datasource
The validation of a datasource is used to filter files not valid or not wanted.

[ValidatorDatasource](https://github.com/humandataincome/hudi-packages-connectors/blob/master/src/utils/validator/validator.datasource.ts) is a class extended by each datasource validator (e.g [ValidatorAmazon](https://github.com/humandataincome/hudi-packages-connectors/blob/master/src/source/amazon/validator.amazon.ts)) and its methods overwritten to match the specific configuration of that datasource.

## Validator Files

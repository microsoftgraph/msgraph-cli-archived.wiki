## Overview

![extension generation](https://github.com/microsoftgraph/msgraph-cli/blob/main/docs/images/msgraph-cli.jpg)

## Prerequisites
* [autorest](https://github.com/Azure/autorest)

## Generate an extension
Clone this repo and run the command below
```
autorest-beta --az --v3 --input-file:.\open-api-docs\beta\your-openapi-file --azure-cli-extension-folder=msgraph-cli-extensions  --use=@autorest/python@5.1.0-preview.2 --use=@autorest/modelerfour@4.14.366
```

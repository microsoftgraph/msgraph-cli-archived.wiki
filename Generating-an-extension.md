## Overview

![extension generation](https://personalize.blob.core.windows.net/graph-explorer-container/generation.jpg?sv=2019-10-10&ss=bqtf&srt=sco&sp=rwdlacuptfx&se=2020-06-22T15:11:34Z&sig=mzjh%2BF%2Fbk3sQbNgWuxjB949fx%2BCciaGPF1gOGT2z9GM%3D&_=1592810009604)

## Prerequisites
* [autorest](https://github.com/Azure/autorest)

## Generate an extension
Clone this repo and run the command below
```
autorest-beta --az --v3 --input-file:.\open-api-docs\beta\your-openapi-file --azure-cli-extension-folder=msgraph-cli-extensions  --use=@autorest/python@5.1.0-preview.2 --use=@autorest/modelerfour@4.14.366
```

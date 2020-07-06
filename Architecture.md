## Overview
![msgraph-cli](https://github.com/microsoftgraph/msgraph-cli/blob/main/docs/images/msgraph-cli.jpg)

**msgraph-cli** has a plugin architecture. **msgraph-cli-core** does not have any cli commands, it loads commands from **command modules** in **msgraph-cli** and generated extensions.

## Command Registration.
Extensions and other **command modules** import **GraphCommandLoader** from **msgraph-cli-core** and use it to register their commands and create a command table. **GraphCommandLoader** is a child of **CLICommandLoader** which is provided by the Knack CLI framework. 

## Loading Commands
In **msgraph-cli-core** we use **MainCommandLoader** to load the **command table** from extensions and command modules.
<!-- META products: [CE, LE, EE, UE, TE] -->
<!-- START doctoc -->
#### Table of contents
- [Overview](#overview)
- [Supported commands](#supported-commands)
<!-- END doctoc -->


### Overview

You can use special commands in the SQL scripts.  
These commands are executed on DBeaver's side, not on the server-side.

### Supported commands

DBeaver supports the following commands:

| Command               | Database | Description                                                                                                                                                                                                                    |
|-----------------------|----------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `@set var = value`    | All      | Sets a script variable.<br/> You can use expressions as a value. Variables can be used as SQL queries input parameters.<br/>For more information see [Dynamic parameter bindings](SQL-Execution#dynamic-parameters-binding) |
| `@unset var`          | All      | Unsets a script variable.                                                                                                                                                                                                      |
| `@echo message`       | All      | Prints message to output log. You can use a macro in a message (for example `${var}`).                                                                                                                                         |
| `@include fileName`   | All      | - Executes a specified file name,<br/> - Can be used in scripts, <br/> - Opens a new SQL console with the specified file and processes SQL queries as in a regular SQL editor.                                                 |
| `@export { ... }`     | All      | Opens the data transfer wizard with predefined settings.<br>For more information see [the main article](Export-Command).                                                                                                    |
| `source fileName`     | MySQL    | The same as `@include` but in MySQL CLI syntax.                                                                                                                                                                                |
| `define var = value`  | Exasol   | The same as `@set` but in Exasol EXAPlus syntax.                                                                                                                                                                               |
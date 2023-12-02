# renamecolTR Transformer
## Purpose
The purpose of this transformer is simply to rename a column by a new name.

## Configuration by using the SQL directly in the configuration file
The specific configuration (as a Datasource) in the [configuration file](configfile) section parameters includes the following parameters:
* **column-name**: Current column name
* **new-name**: New column name

**Data sources configuration**
* **Inputs** : 1 input
* **Outputs** : 1 output

Configuration example:
```
    { 
        "id": "T1",
        "classname": "pipelite.transformers.renamecolTR",
        "inputs" : [ "S1" ],
        "outputs" : [ "S2" ],
        "parameters": {
            "column-name": "concept:name",
            "new-name": "MyNewCol"
        }   
    }
    ... ] ...
```
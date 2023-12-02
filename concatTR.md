# concatTR Transformer
## Purpose
The purpose of this transformer is to concatenate (or make the equivalent of a SQL union) several data sources.

## Configuration by using the SQL directly in the configuration file
The specific configuration (as a Datasource) in the [configuration file](configfile) section parameters includes no specifics parameters.

**Data sources configuration**
* **Inputs** : several inputs
* **Outputs** : 1 output

Configuration example:
```
    "transformers":  [ { 
        "id": "Concat Transformer",
        "inputs" : [ "E1", "E2" ],
        "outputs" : [ "L1" ],
        "classname": "pipelite.transformers.concatTR"
    },
    ... ] ...
```
# profileTR Transformer
## Purpose
This transformer aims at analysing and so profiling one or many datasets. It can provides severavl informations on the dataset(s) like:
* all the column name
* The column types
* The column patterns
* The number of Null values
* The number of distinct values
* The top values
* The frequency distribution of the values 

It works in a very simple way and can accept many datasets in input. The file generated can be a json file or an HTML file. The image below shows the html result:
![](./img/profile.png)

## Configuration by using the SQL directly in the configuration file
The specific configuration (as a Datasource) in the [configuration file](configfile) section parameters inclues the following parameters:
* **directory**: directory where the file generated will be created
* **filename**: filename to generate
* **maxvaluecounts** : Maximum list of values used for the: Top Values, patterns and type detection analysis
* **output** html or json (rendering file)

Configuration example:
```
    "transformers":  [     
    { 
        "id": "profiling",
        "classname": "pipelite.transformers.profileTR",
        "inputs" : [ "Source A", "test" ],
        "parameters": {
            "directory" : "tests/data/out",
            "filename" : "test.html",
            "maxvaluecounts": 10,
            "output": "html"
        }
    }
    ... ] ...
```
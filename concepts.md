# Main Concepts in pipelite

To understand how pipelite works and/or if you also need to extend its capabilities you need to figure out how it works first, and the concepts around that solution. First of all datapipes works by building Data Pipelines. The Data Pipeline concept is of course the most important one and will be detailed below.

## The Data Pipeline
Each Data Pipeline is a simple or complex data flows which gather the data from different sources, makes some needed transformation (optional) to finally load the result into one or several other Data sources. Each pipeline can be very simple like this one:
```mermaid
graph TD;
    Access-to-the-Data-Source-1-->Read-the-dataset-1;
    Read-the-dataset-1-->Transform-dataset-1;
    Transform-dataset-1-->Access-to-the-Data-Source-2;
    Access-to-the-Data-Source-2-->Write-to-the-Data-Source-2;
```
Or by connecting to several Data sources and using multiples transformations you can also build more complex pipelines like this one:
```mermaid
graph TD;
    Access-to-the-Data-Source-1-->Read-the-dataset-1;
    Access-to-the-Data-Source-2-->Read-the-dataset-2;
    Read-the-dataset-1-->Transform-dataset-1;
    Read-the-dataset-2-->Transform-dataset-1;
    Read-the-dataset-2-->Transform-dataset-2;
    Transform-dataset-1-->Access-to-the-Data-Source-3;
    Transform-dataset-1-->Access-to-the-Data-Source-4;
    Transform-dataset-2-->Access-to-the-Data-Source-4;
    Access-to-the-Data-Source-3-->Write-to-the-Data-Source-3;
    Access-to-the-Data-Source-4-->Write-to-the-Data-Source-4;
```

## The ETL pattern
Separating the duty is something very important if you manage to build solid and extensible Data Pipelines. That's the reason why it's important to follow the ETL Pattern. pipelite by design separates the Extractions (E) from the Transformations (T) and of course the Loadings (L).  

The Extraction and loading address the same kind of assets : a Data Source so they are managed in the same object in pipelite. This object can of course manage read and write depending on the configuration it is called during the extraction (read) or the loading (write). 

*Note: the pipelite code separate the datasources wrappers and classes and the transformers. A Python developer just have to create a new class and inherit from the datasource/transformer parent to create a new customized asset ... if needed.*



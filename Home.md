![](img/logo_transp_med.png)
# The pipelite Project
The purpose of this solution is to build and execute Data Pipelines. Nothing new under the sun of course, however it aims to make this task very easy and by just using some configuration to build those data pipelines. in other words by using pipelite you can create quite powerful data intergation stuff without typing any lines of code !  

**pipelite is a Data Pipeline solution by design !**  

The way this solution is built is also totally extensible and enables all developers to extend its capabilities by addin new Data connectors and/or data pipelite.transformers.

🚀 Currently this solution provides data access and load from these data sources :  
✅  External file (csv)  
✅  External Excel Spreadsheet (xls, xlsx, xlsm, xlsb, odf, ods and odt) (read only)
✅  External XES File (read only)
✅  ODBC Data Sources (checked with SQL Server, SQLite) by using an configurable SQL query (Read Only)  
✅  SAP Read Table via SAP RFC (Read Only)  

🚀 And provides those transformers  
✅ Pass Through (Ex. just to change the Data Sources names IN-OUT)
✅ Concat 2 Data sources  
✅ Lookup with 2 data sources  
✅ Substring from a column  
✅ Changing column names  
✅ Managing column transformation (by using Jinja)

**But, I just told you ... this is the beggining and pipelite is designed to be extensible ... so if you want to collaborate by creating new connectors and/or transformers, just join the community ;-)**
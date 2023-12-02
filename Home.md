![](img/logo_transp_med.png)
# The pipelite Project
The purpose of this solution is to build and execute Data Pipelines. Nothing new under the sun of course, however it aims to make this task very easy and by just using some configuration to build those data pipelines. in other words by using pipelite you can create quite powerful data intergation stuff without typing any lines of code !  

**pipelite is a Data Pipeline solution by design !**  

The way this solution is built is also totally extensible and enables all developers to extend its capabilities by addin new Data connectors and/or data pipelite.transformers.

### 🚀 Currently this solution provides data access and load from these data sources :  
📄  [External file (csv)](csvFileDS)  
📑  [External Excel Spreadsheet (xls, xlsx, xlsm, xlsb, odf, ods and odt) (read only)](excelFileDS) 
📃  [External XES File (read only)](xesFileDS)  
📤  [ODBC Data Sources (checked with SQL Server, SQLite) by using an configurable SQL query (Read Only)](odbcDS)  
🏢  [SAP Read Table via SAP RFC (Read Only)](sapDS)  
🎢  [ABBYY Timeline PI(write only in Repository)](piDS)  

### 🚀 And provides those transformers  
🔀 [Pass Through (Ex. just to change the Data Sources names IN-OUT)](passthroughTR)  
📶 [Dataset Profiling](profileTR)  
🔂 [Concat 2 Data sources](concatTR)  
🆖 [SubString](extractstrTR)  
🆒 [Column Transformation](jinjaTR)  
🔃 [Join data sources](joinTR)   
🔤 [Rename Column Name](renamecolTR)  


**This is the beggining and pipelite is designed to be extensible ... So if you have in mind some new good stuff in mind you'd like to add, just join the community ;-)**
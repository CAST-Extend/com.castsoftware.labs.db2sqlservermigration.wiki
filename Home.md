Welcome to the com.castsoftware.labs.db2sqlservermigration wiki!


>Warning: The Extension described in this document is delivered as-is. This Extension is made available by CAST User Community and governed by Open Source License. Please consider all necessary steps to validate and to test the Extension in your environment before using it in production.        
The extension is published under GNU LGPL v3 open source license

# Introduction
# Introduction
This extension adds support for **DB2** .sql , *.java , *.properties file.
It manages the following aspects:
* Create property for the code line to address the modified specification of DB2 to SQL Server 
* Application reference pattern  ***.sql** ,***.cs*****.java** , ***.properties** files
* Reference pattern  pre-defined in  xml config  file  of the extension. 

Support for Db2 ..**.sql files
Reference pattern pre-defined in  XML config file Search tag of the extension. 

Support for ..**.cs files
Reference pattern pre-defined in  XML config file csharpfileSearch tag of the extension. 

Support for ..**.java files
Reference pattern pre-defined in  XML config file javafileSearch tag of the extension. 
 
Support for ..**.properties files
Reference pattern pre-defined in xml config file propertiesfileSearch tag of the extension. 
  > Define the following in config 
* 	RegexPattern (Default)
* 	propertyname (pre-defined in the extension) 
* 	Rulename(pre-defined in the extension) 

It manages the following aspects:
* Create property for following DB2 Ref in sql code to help SQL Server code specification:
  - Modified Built In functions between Db2 & SQL Server
  - Modified Data Types  between Db2 & SQL Server
    Modified language expressions between Db2 & SQL Server
   

  
# In what situation should you install this extension?
This extension is client specific User community extension,  When your  application needs Db2 to SQL Server migration, and has **.SQL** file especially need to capture listed of code lines need to be refactored during migration progress and sizing.

## Use cases

This extension provides the following support:
* **Knowledge Discovery** : a green tick indicates that Impact Analysis within Enlighten is supported, as far as links accuracy permits
* **Sizing**: a green tick indicates that the quality model can measure technical sizes
* **Quality**: a green tick indicates that a minimum set of code Migration bookmark Rules category exists and need manual attention.

| Knowledge Discovery | FP count  | Sizing | Quality |
|:-------------------:|:---------:|:------:|:-------:|
| ![](https://github.com/CAST-Extend/resourceALT/blob/master/check.png) | ![](https://github.com/CAST-Extend/resourceALT/blob/master/error.png) | ![](https://github.com/CAST-Extend/resourceALT/blob/master/error.png) | ![](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)| 


# Db2  versions compatibility

This extension is compatible with following versions :

|  version   | Supported | Comment |
| -----------------------------|:---------:|:--------|
| IBM DB2 for LUW, OS/400 and z/OS 11.x, 10.x, 9.x, 8.x and 7.x  |   ![Supported](https://github.com/CAST-Extend/com.castsoftware.uc.peoplesoft.security/blob/master/check.png)  |   |
| Microsoft SQL Server 2019, 2017, 2016, 2014, 2012 and 2008       |   ![Supported](https://github.com/CAST-Extend/com.castsoftware.uc.peoplesoft.security/blob/master/check.png)  |   |

# CAST AIP compatibility

This extension is compatible with all AIP versions from 8.3.3 + and will be also in future versions.
It relies on Extension SDK API, and comes with its own AIP upgrade (backward compatible)

# Supported DBMS servers

This extension is compatible with the following DBMS servers (hosting the Analysis Service):

| CAST AIP release       | CSS2 & CSS3 | Oracle | Microsoft |
| -----------------------|:----:|:------:|:--------: |
| All supported releases |   ![Supported](https://github.com/CAST-Extend/com.castsoftware.uc.peoplesoft.security/blob/master/check.png)  |    ![Not Supported](https://github.com/CAST-Extend/com.castsoftware.uc.peoplesoft.security/blob/master/error.png)   |    ![Not Supported](https://github.com/CAST-Extend/com.castsoftware.uc.peoplesoft.security/blob/master/error.png)    | 

# Configuration instructions

Once registered (Manage Extension with Server Manager), this extension process .SQL Db2sqlserver migration after analysis in Application unit.
![](https://github.com/CAST-Extend/com.castsoftware.labs.db2sqlservermigration/master/ibmdb.png)

* Save settings


# Operation instructions

## Source preparation and analysis configuration instructions
Extension  will work  at application level (after all analyzers)


 
## Analysis Dependency 
    
    product SQL Analyzer >= 2.1.0
   

* Check Application Unit content
   ![](https://github.com/CAST-Extend/com.castsoftware.labs.db2sqlservermigration/blob/master/log.png)
  * properties created will be reported in the log. The content will also reflect this.
    

# What results can you expect?
Support for SQL Server Db2 migration and code reference line
![](https://github.com/CAST-Extend/com.castsoftware.labs.db2sqlservermigration/blob/master/dashboard.png)

## List of custom objects: 
None
## List of links between custom objects:
None
## Sample graphical view in Enlighten:
![](https://github.com/CAST-Extend/com.castsoftware.labs.db2sqlservermigration/blob/master/fetchCapture.PNG)

## List of quality rules 
*  Identify SQL language elements from Db2 to SQL Server.
*  Data type mapping from Db2 to SQL Server.
*  Identify Db2 Built-in SQL functions to SQL Server.
*  Identify SQL SELECT statement from Db2 to SQL Server.
*  Identify CREATE DATABASE statement from Db2 to SQL Server.
*  Identify CREATE TABLE statement from Db2  to SQL Server.
*  Identify CREATE INDEX statement from Db2  to SQL Server.
*  Identify stored procedures from IBM Db2 to SQL Server.
*  Identify user-defined functions from Db2 to SQL Server.
*  Identify procedural SQL statements used in stored procedures, functions and triggers from IBM Db2 need refactor for SQL Server.
*  Identify SQL statements from Db2 to SQL Server.



# Known issues

- None reported


# Limitations and potential enhancements
Dependency  : SQL Analyzer and AIP 8.3.3
Limitation :  Db2sqlservermigration will scan db2 *.sql file only

Below Db2sqlservermigration file extension is for code reference and modernization support only.

# Versions

## Version 2.1.0 Release Notes
*  First public version

## Version 2.5.1 Release Notes
*  Added support for cs, java & properties file. (Note: Append tags & search keys  to parsedefine.xml on target file extension)

## Version 2.5.2 Release Notes
*  Fixed few bugs
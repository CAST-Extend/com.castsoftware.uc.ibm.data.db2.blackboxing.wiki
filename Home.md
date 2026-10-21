Welcome to the com.castsoftware.uc.ibm.data.db2.blackboxing wiki!
>Warning: The Extension described in this document is delivered as-is. This Extension is made available by CAST User Community and governed by Open Source License. Please consider all necessary steps to validate and to test the Extension in your environment before using it in production.        
The extension is published under GNU LGPL v3 open source license


# Table of content
- [Introduction](#introduction)
- [In what situation should you install this extension?](#situation)
- [CAST AIP versions compatibility](#AIPcompatibility)
- [Supported DBMS servers](#SupportedDBMS)
- [Configuration instructions](#Configuration)
- [Operation instructions](#Operation)
   - [Source preparation and analysis configuration instructions](#preparation)
   - [Analysis processing](#Analysis)
   - [Checks to be performed upon analysis](#Checks)
- [What results can you expect?](#expect)
   - [List of quality rules](#rules)
- [Known issues](#KnownIssues)
- [Limitations and potential enhancements](#Limitations)

<a name="introduction"></a>
# Introduction 
This extension provides blackbox files used for C/S link resolution inside the .NET analyzer, as well as User Input Data Flow Security Analyzer.     
This must be used even when the Dataflow Analyzer is not enabled, since .NET Analyzer uses CASTIL for accurate C/S links resolution (dataflow mode).      

<a name="situation"></a>
# In what situation should you install this extension?
When your .NET application uses `IBM.Data.DB2` (the namespace for IBM Data Server Provider for .NET) as a persistence layer.    
This can be detected with both a reference to an assembly or to a NuGet package in .csproj or .vbproj project file, such as :    
`<Reference Include="IBM.Data.DB2, Version=9.7.4.4, Culture=neutral, PublicKeyToken=7c307b91aa13d208, processorArchitecture=AMD64">`  
and/or   
<Reference Include="IBM.Data.Informix, Version=4.0.0.2, Culture=neutral, PublicKeyToken=7c307b91aa13d208, processorArchitecture=x86">
and/or similar references   

This can be also detected with the following `using clause` in .cs source files :   
`using IBM.Data.DB2;`  
`using IBM.Data.Informix;`  

This can be also detected with the following `Imports clause` in VB.NET source files :   
`Imports IBM.Data.DB2`   
   
Alternatively, after analysis, how can one notice such a configuration is required ?   
When a IBM Data Server Provider for .NET provider method is listed in the `SecurityAnalysis log` in the paragraph `'Method without neither implementation nor definition for the current flaw search:'`:     
 [IBM.Data.DB2]IBM.Data.DB2.DB2Command.ExecuteNonQuery()    
 [IBM.Data.DB2]IBM.Data.DB2.DB2Command.ExecuteReader()    
 [IBM.Data.DB2]IBM.Data.DB2.DB2Command.get_Parameters()    
 [IBM.Data.DB2]IBM.Data.DB2.DB2Command.set_CommandText([mscorlib]System.String)    
 [IBM.Data.DB2]IBM.Data.DB2.DB2Connection.+ctor([mscorlib]System.String)    
 [IBM.Data.DB2]IBM.Data.DB2.DB2Connection.Close()    
 [IBM.Data.DB2]IBM.Data.DB2.DB2Connection.CreateCommand()    
 [IBM.Data.DB2]IBM.Data.DB2.DB2Connection.Open()    
(and more...) 

Note: with release of Security Analyzer 1.0.3-funcrel and above, these messages will be enriched with the number of calls detected, like :   
 [IBM.Data.DB2]IBM.Data.DB2.DB2Command.ExecuteNonQuery() (12)   
 [IBM.Data.DB2]IBM.Data.DB2.DB2Command.ExecuteReader() (15)    

It means the methods are **external** (no implementation = no .cs files) and **no definition** exist for the method's semantic.   
These persistence / data access methods need a definition for the security analyzer to start a flaw search: this a CRUD method: it access the database.     

BTW, we recognize the CRUD methods `ExecuteNonQuery()` and `ExecuteReader()` (inherited and overloaded) of `ADO.NET IDbCommand interface`. [IDbCommand interface](https://docs.microsoft.com/fr-fr/dotnet/api/system.data.idbcommand?view=net-6.0)

**List of supported libraries and classes** for the last release :    

| Library name             | namespace or class               | promoted in AIP since V. |promoted in .Net Analyzer since V. |
| -------------------------|:-------------------------------- |:------------------------ |:--------------------------------- |
| IBM Data Server Provider for .NET | IBM.Data.DB2.DB2Command, DB2DataAdapter           | SecAna 1.0.3-funcrel | 1.4.11-funcrel |
| IBM Data Server Provider for .NET | IBM.Data.Informix.IfxCommand,   _IfxDataAdapter_  | SecAna 1.0.3-funcrel | 1.4.11-funcrel |
| IBM Data Server Provider for .NET Core | IBM.Data.DB2.Core.DB2Command, DB2DataAdapter | SecAna 1.0.3-funcrel | 1.4.11-funcrel |

**Upside** (not yet supported) :  
| Library name             | namespace or class               | support                           |
| -------------------------|:-------------------------------- |:--------------------------------- |
| IBM.Data.DB2.iSeries     | IBM.Data.DB2.iSeries.iDB2Command     |   Not yet                     |  
| IBM.Data.DB2.iSeries     | IBM.Data.DB2.iSeries.iDB2DataAdapter |   Not yet                     | 
| Net.IBM.Data.Db2         | IBM.Data.Db2                         |   Not yet                     |
<a name="AIPcompatibility"></a>
# CAST AIP versions compatibility

This extension is compatible with **all AIP versions from 8.3.3 and 8.4.0** and above, and will be also in future versions.

<a name="SupportedDBMS"></a>
# Supported DBMS servers

This extension is compatible with the following DBMS servers (hosting the Analysis Service):

| CAST AIP release       | CSS3 and CSS4 | Oracle | Microsoft |
| -----------------------|:----:|:------:|:--------: |
| All supported releases |   ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)  |    ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)   |    ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)    | 


<a name="Configuration"></a>
# Configuration instructions

Once registered, this extension is integrated to the normal process of CAST analysis.

<a name="Operation"></a>
# Operation instructions

<a name="preparation"></a>
## Source preparation and analysis configuration instructions
Follow the process described in [Dataflow SME kit](https://extend.castsoftware.com/V2/packages/com.castsoftware.labs.dataflow.sme.kit)

<a name="Analysis"></a>
## Analysis processing

Analysis will be conducted as follow:       
Follow the process described in [Dataflow SME kit](https://extend.castsoftware.com/V2/packages/com.castsoftware.labs.dataflow.sme.kit)    
You should define all methods encountered in the dataflow search, unless they will stop the search.    

<a name="Checks"></a>
## Checks to be performed upon analysis

As for any analysis, the following checks must be performed in order to ensure correct results:       
* Check the logs described below:     
**SecurityAnalyzer.log**     
1) Check that the 2 custom blackbox files named **`IBM.Data.DB2.1.0.0`** and **`IBM.Data.Informix.1.0.0`** (version will vary) has been loaded correctly as follow:              

2020-09-03 08:56:56,403 [1] INFO  Adding blackbox C:\ProgramData\CAST\CAST\Extensions\com.castsoftware.uc.ibm.data.db2.blackboxing.1.0.0\configuration\blackboxes\IBM.Data.DB2.blackbox.xml    
2020-09-03 08:56:56,403 [1] INFO  Validating IBM.Data.DB2.1.0.0   
2020-09-03 08:56:56,403 [1] INFO  Adding blackbox C:\ProgramData\CAST\CAST\Extensions\com.castsoftware.uc.ibm.data.db2.blackboxing.1.0.0\configuration\blackboxes\IBM.Data.Informix.blackbox.xml      
2020-09-03 08:56:56,403 [1] INFO  Validating IBM.Data.Informix.1.0.0       


Please note that the .Net Analyzer (as of 1.4.10-funcrel) still produces a WARN message for the loading of each target method definition (while DataflowRunner does not, which is better) :    
2020-08-21 09:14:44.668322	Warning	MODULMSG ; Job execution	A method overrides that existing method: [cast#lib]Database.write([cast#lib]!!0), several times.      


2) Check that the search **!!!Process flaw 7 of 25: SQL injection & Second order SQL injection & SQL injection through API requests (target=Database.write)** has couple of entrypoints (the number of calls to database target methods (SqlExecute, executeScalar, queryXYZ,...). This is the number of flaw searches.     
**`Tested= 0 entrypoints, Found= 0 flaws`**     (or very low number of targets) would be the sign that either the application does not use any support MySQL provider directly, or that the blackbox did not apply correctly.    


<a name="expect"></a>
# What results can you expect?

Flaw searches for following QRs will be enabled for .NET applications using one of the supported MySQL provider libraries.     
"Avoid SQL injection vulnerabilities"     
"Avoid second order SQL injection"     
"Avoid SQL injection vulnerabilities through API requests"     

Less unsure links submitted to ALV (Automatic Link Validator) and DLM (if ALV fails to ignore them, and thus skip them) thanks to the `useLink` param (Database target is the same as useLink param).
       

Starting from these newly defined targets, the searches will try to resolve the parameters and eventually find a tainted input.      

<a name="rules"></a>
## List of quality rules

none


<a name="KnownIssues"></a>
# Known issues

- none

<a name="Limitations"></a>
# Limitations and potential enhancements

- Add definition for second order injection (Network.readDatabase)   
- define additional classes/methods (see comments in blackbox files)   
- especially, add IBM.Data.DB2.DB2XmlAdapter : see https://www.ibm.com/docs/en/db2/11.1?topic=dc-methods-21  --> method FillSQL
- methods other than data access should be defined as collection, in order to favor DF engine not to stop on undefined methods (DF inside .NET Analyzer does not use on-the-fly algo).    


## Release Notes

## Version 1.0.0 Release Notes
* Initial extension, with partial support for IBM.Data.DB2.DB2DataAdapter, IBM.Data.DB2.DB2Command , IBM.Data.Informix.IfxCommand classes   

## Version 1.1.0 Release Notes
* Enhanced coverage, with full support for IBM.Data.DB2.DB2DataAdapter, IBM.Data.DB2.DB2Command , IBM.Data.Informix.IfxCommand classes   
* Additional support, for IBM.Data.DB2.Core, with full support for IBM.Data.DB2.Core.DB2DataAdapter, IBM.Data.DB2.Core.DB2Command classes   
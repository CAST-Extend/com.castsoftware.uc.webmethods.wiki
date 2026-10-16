Welcome to the com.castsoftware.uc.webmethods wiki!
>Target audience: This document is to be used in the use of Technology Extension for webMethods made available by the Community of CAST Users by IT professionals experienced in operating CAST AIP platform for Application analysis.

***
>Warning: The Extension described in this document is delivered as-is. This Extension is made available by CAST User Community and governed by Open Source License. Please consider all necessary steps to validate and to test the Extension in your environment before using it in production.

# Table of content
- [Description](#description)
- [Compatibility](#compatibility)
- [Prerequisites & Installation](#Prerequisites)
- [How to use](#Operation)
- [What results can you expect?](#expect)
   - [List of object types](#objectTypes)
   - [List of quality rules](#rules)
- [Known Limitations and Possible evolutions](#Limitations)
- [Version Of Documentation used](#VersionOfDoc)
- [Release Notes](#RNs)

<a name="description"></a>
# 1. Description
This extension analyzes **webMethods Integration Server** applications. The extension should be used in the following situation:
The application boundary has webMethods Integration Server source code.

## 1.1 Version

* See Release Notes at the bottom of the WiKi.   

## 1.2 Use cases

* Technology: **webMethods Integration Server**
* Techno type: **EAI / BPM**

This extension provides the following support:        
**Quality and Sizing:** a green tick indicates that this extension provides sufficient granularity in object and links representation, allowing the various flavors of Knowledge Discovery and Impact Analysis (Enlighten and reports).       
**Function Points (transactions):** a green tick indicates that OMG Function Point counting and Transaction Risk Index are supported.        
**Quality:** a green tick indicates that this extension has a minimum set of Quality Rules.         
**Sizing:** a green tick indicates that this extension can measure Technical Size (Number of each object types).      


| KD       | Function Points (transactions) | Quality | Sizing |
| -----------------------|:----:|:------:|:--------: |
| ![Supported](https://github.com/CAST-Extend/com.castsoftware.uc.peoplesoft.security/blob/master/check.png) |   ![Supported](https://github.com/CAST-Extend/com.castsoftware.uc.peoplesoft.security/blob/master/check.png)  |    ![Supported](https://github.com/CAST-Extend/com.castsoftware.uc.peoplesoft.security/blob/master/check.png)   |    ![Supported](https://github.com/CAST-Extend/com.castsoftware.uc.peoplesoft.security/blob/master/check.png)    | 

<a name="compatibility"></a>
# 2. Compatibility

## 2.0 Language versions compatibility

| webMethods Version                      | Supported   | Comment                                       |
| --------------------------------------  | ----------- |  -------------------------------------------- |
| webMethods Microservices Runtime (MSR)  | Likely not  | Since 10.1–10.3, first called “Microservices Container” |
| webMethods Integration Server 11.x      | Likely      | 11.0 announced 6 déc. 2023                    |
| webMethods Integration Server 10.x      | Yes         | 10.3 analyzed regularly in 2020               |
| webMethods Integration Server 9.x       | Yes         | 9.12.0.0.91 analyzed (tests) in July 2020     |
| webMethods Integration Server 8.0       | Yes         |                                               |
| webMethods Integration Server 7.1.x     | Yes         |                                               |
| webMethods Integration Server 6.5 SP1   | Yes         |                                               |
| webMethods Integration Server 6.1       | Yes         |                                               |
| webMethods Integration Server 6.0.1     | Yes         | Used to develop the solution, in 2006         |

## 2.1 CAST AIP Compatibility

This extension is compatible with **AIP from 7.3.0 to 8.3.55**, and will be also in future versions.
It relies on `Universal Importer`, and on DMT' `Generic Extraction` entry.
It is still not compatible with CAST Imaging Console as of Console 2.11.0-beta1 / dec 2023. See [Console limitations](https://doc.castsoftware.com/display/AIPCONSOLE/Current+constraints+and+limitations#Currentconstraintsandlimitations-AIPConsoledoesnotsupportalltechnologiesalreadysupportedbyCASTAIP). 

# Supported DBMS servers

This extension is compatible with the following DBMS servers (hosting the Analysis Service):

| CAST AIP release       | CSS3 and CSS4 | Oracle | Microsoft |
| -----------------------|:----:|:------:|:--------: |
| All supported releases |   ![Supported](https://github.com/CAST-Extend/com.castsoftware.uc.peoplesoft.security/blob/master/check.png)  |    ![Supported](https://github.com/CAST-Extend/com.castsoftware.uc.peoplesoft.security/blob/master/check.png)   |    ![Not Supported](https://github.com/CAST-Extend/com.castsoftware.uc.peoplesoft.security/blob/master/error.png)    | 

## 2.2 Other technology compatibility
No additional information available

## 2.3 Recent implementations 

| Date             | CAST version |  Extension version          | Key notes     |
| ---------------- | ------------ |  -------------------------- | ------------- |
| February 2016    | 7.3.5        | 3.1 + custom postprocessor  |  see AGR      |
| 2018-2019        | 8.3.6        | 3.1 + custom postprocessor  |  see AGR      |
| July 2020        | 8.3.16       | 3.1 + custom postprocessor  |  see AGR      |
| July 2020        | 8.3.25       | 4.0.2, 4.0.3                |  see AGR      |

<a name="Prerequisites"></a>
# 3. Prerequisites & Installation

## 3.1 Prerequisites
The following table gives the complete list of technical prerequisites to be met before installing the Extension:

* An installation of any compatible release of CAST AIP (see table above)
 
## 3.2. Installation Instructions
* **Download** the extension from CAST Extension Downloader
* With Server Manager, **Manage Extension** and select the lastest version of "**_Technology Extension for webMethods_**"
* For AIP 8.0.x to 8.2.x, **Edit** Dashboard Service and **Import Assessment Model** (from CENTRAL to MNGT schema)
** This last step is no more required with AIP 8.3+

<a name="Operation"></a>
# 4. How to use

## 4.1 Features and Environment
TBD

## 4.2 Analysis Strategy
This analyzer relies on a preprocessor to analyze webMethods export files (packages).
Then, the .uax files will be delivered through the DMT 'Generic Extractor' entry, and a **Universal Importer job** will import the objects and links instances.

## 4.3 Extension of Technology Coverage, with UA/UI
In case of UA/UI, the Extension is extending technology coverage for CAST operations. The specifics below indicate how to operate such Extension.

The source code for webMethods IS need to be submitted to preprocessing with the following file extensions:

| Source Type   | Required Extension|  Mandatory/Optional |  Comment                                                   |
| ------------- | ----------------- |  ------------------ | ---------------------------------------------------------- |
| Flow services| flow.xml, node.ndf, node.idf, ...  | Mandatory  |                                                     |
| Java services| *.java                             | Mandatory  |                                                     |
| ACL files    | *_nodeACLS.xml                     | Optional   | If absent, then simply ignore or disable the quality rule webMethods: ACL Services Settings; ID=2000038|
| Connection definition files| *.xml                | Optional   | If absent, then simply ignore or disable the quality rule webMethods: Don't mix explicit and implicit transactions; ID=2000156|

The folder structure must be same as under IntegrationServer root folder :     
webMethods6   
-----IntegrationServer   
----------lib    
----------packages    
  
The packages folder contains the standard (pub, wm, …) and customer specific packages.     
If you deliver the IntegrationServer directory, purge all directories (logs, datastore, doc, …) except packages and lib (especially the logs directory!).

The ACL file : Simply place them in the packages directory.   
The Connection definition files : Simply place them in the packages directory.


### Pre-processors for UAs/UIs
Preprocessing of source code has to be launched before source code delivery.

1. **Go to** (or duplicate in a work folder)  TOOLS\1_PREPROCESSOR	
2. **Adapt** the configuration file   
3. Make sure the wMPrivateServices.cfg file is in the same directory  
4. **Launch** the WebMethods Extractor    
5. **Extraction starts** and executes the steps for all configured objects. This step can take 10-30 or 60 minutes.      
6. **Inspect** carefuly the Extractor log : file WebMethods_MY_PROJECT.log saved in \OUTPUT\UAX folder.   
7. **Go to** (or duplicate in a work folder)  TOOLS\1p_POSTPROCESSOR_for_7.3+   
8. **Adapt** variables at the top of the BAT script 01bis_For_DMT_7.3+_Generate_UAXdirectory_for_webMethods.bat   
9. Run the BAT script for root folder    
10. Move generated .uaxdirectory to the folder having the .uax files    
11. Remove the wm_is_project instance from first .uax file  (1_WEBMETHODS_base.uax in \OUTPUT\UAX folder)  
12. Repeat steps 8. to 10. for the nodeUAX folder .uax file postprocessing
13. Merge the 2 .uaxdirectory files
14. Adapt the provided !WM_Project.uax file defining the wm_is_project instance  

### Analysis configuration in CMS / DMT :  
In CMS, add a Version.  
In DMT, add a package of type `Generic Extraction`.  
Configure with `!wM_for_8.3.x_Extraction.uaxdirectory` and project type `wm_is_project`.  


<a name="expect"></a>
# 5. What results can be expected
Once the analysis/snapshot generation has completed. The following objects and links will be available in the Analysis Service.
In addition, the following Quality Rules and technical sizes will be available is CAST Dashboards 

## 5.1 Outputs
No additional information is available

<a name="objectTypes"></a>
## 5.2 Object types

Upon analysis of webMethods flow (IS) and Modeler export files, the following objects can be created:

| rid   | icon   | Object type (description)     |
| ----- | ------ |  ---------------------------- |
| <rid> | <icon> | WebMethods Integration Server |
| <rid> | <icon> | WebMethods Package |
| <rid> | <icon> | WebMethods Folder |
| <rid> | <icon> | WebMethods Service |
| <rid> | <icon> | WebMethods Flow Service |
| <rid> | <icon> | WebMethods Java Service |
| <rid> | <icon> | WebMethods Adapter Service |
| <rid> | <icon> | WebMethods Trigger |
| <rid> | <icon> | WebMethods Document |
| <rid> | <icon> | WebMethods Specification |
| <rid> | <icon> | WebMethods ConnectionData |
| <rid> | <icon> | WebMethods Adapter |
| <rid> | <icon> | WebMethods FlatFile Schema |
| <rid> | <icon> | WebMethods Document Part Holder |
| <rid> | <icon> | WebMethods WebService Descriptor |
| <rid> | <icon> | WebMethods Schema |
| <rid> | <icon> | WebMethods Record |
| <rid> | <icon> | WebMethods Flow Invoke |
| <rid> | <icon> | WebMethods Flow Loop |
| <rid> | <icon> | WebMethods Flow Branch |
| <rid> | <icon> | WebMethods Flow Sequence |
| <rid> | <icon> | WebMethods Flow Exit |
| <rid> | <icon> | WebMethods Flow Retry |
| <rid> | <icon> | WebMethods Flow Map |
| <rid> | <icon> | WebMethods Trigger Condition |
| <rid> | <icon> | WebMethods Unused Parameter |
| <rid> | <icon> | WebMethods JMS Queue |
| <rid> | <icon> | WebMethods Adapter Notification |
| <rid> | <icon> | WebMethods JDBC Adapter Service |
| <rid> | <icon> | WebMethods ERP Adapter Service |
| <rid> | <icon> | WebMethods Modeler Business Process |
| <rid> | <icon> | WebMethods Modeler Action Node |
| <rid> | <icon> | WebMethods Modeler Data Item |
| <rid> | <icon> | WebMethods Modeler Group Node |
| <rid> | <icon> | WebMethods Modeler Control Connection |
| <rid> | <icon> | WebMethods Modeler Entity Folder |
| <rid> | <icon> | WebMethods Modeler File |
| <rid> | <icon> | WebMethods Modeler Sub Process Node |



## 5.3 Links

The list of links can been be reverse engineered from the metamodel.xml.
Documenting is a WIP.

<a name="rules"></a>
## 5.4 Quality Rules

### List of quality rules - per technical criteria

| 61001       | Architecture - Multi-Layers and Data Access                                                   | 
| ------------|:----------------------------------------------------------------------------------------------|
| 2000014     | webMethods: Top level Services Critical Attributes Settings                                   |
| 2000020     | webMethods: Avoid non public Services Calls                                                   |
| 2000106     | webMethods: Verify that the existing package dependencies have been declared                  |
| 2000196     | webMethods: Avoid circular dependencies between packages                                      |
| 2000210     | webMethods: Avoid non public native Services Calls from Flow                                  |
| 2000214     | webMethods: Avoid non public native Services Calls from Java Services                         |


| 61013       | Architecture - Object-level Dependencies                                                      | 
| ------------|:----------------------------------------------------------------------------------------------|
| 2000028     | webMethods: Avoid Startup Services outside Startup Folder                                     |
| 2000030     | webMethods: Avoid Shutdown Services outside Shutdown Folder                                   |
| 2000170     | webMethods: A service should not be called more than X times                                  |
| 2000180     | webMethods: Avoid calls to services in LOOP                                                   |
| 2000208     | webMethods: Avoid multiple LOOPs in service                                                   |


| 61009       | Complexity - Algorithmic and Control Structure Complexity                                     | 
| ------------|:----------------------------------------------------------------------------------------------|
| 2000016     | webMethods: Avoid folder containing too many Services                                         |
| 2000116     | webMethods: Avoid MAPs containing more than 2 Transformers                                    |
| 2000152     | webMethods: Avoid REPEAT in service flows                                                     |


| 61031       | Complexity - Empty Code                                                                       | 
| ------------|:----------------------------------------------------------------------------------------------|
| 2000040     | webMethods: Avoid disabled Steps                                                              |


| 61017       | Documentation - Naming Convention Conformity                                                  | 
| ------------|:----------------------------------------------------------------------------------------------|
| 2000000     | webMethods: Folder Naming Convention                                                          |
| 2000006     | webMethods: Java Services Naming Convention                                                   |
| 2000008     | webMethods: Flow Services Naming convention                                                   |
| 2000010     | webMethods: Document Naming Convention                                                        |
| 2000012     | webMethods: Trigger Naming Convention                                                         |
| 2000160     | webMethods: Packages Naming Convention                                                        |
| 2000182     | webMethods: Root Folder Naming Convention                                                     |
| 2000220     | webMethods: Dictionary Naming Convention - prefix control                                     |
| 2000222     | webMethods: Schema Naming Convention - prefix control                                         |
| 2000224     | webMethods: WebService Descriptor Naming Convention - prefix control                          |


| 61006       | Documentation - Style Conformity                                                              | 
| ------------|:----------------------------------------------------------------------------------------------|
| 2000198     | webMethods: Limit variables scope in Flow commands                                            |
| 2000202     | webMethods: Use Group mapping instead of simple mappings when it is possible                  |
| 2000204     | webMethods: Drop unused variables                                                             |


| 61028       | Documentation - Volume of Comments                                                            | 
| ------------|:----------------------------------------------------------------------------------------------|
| 2000004     | webMethods: Avoid undocumented Flow steps                                                     |


| 61019       | Efficiency - SQL and Data Handling Performance                                                | 
| ------------|:----------------------------------------------------------------------------------------------|
| 2000042     | webMethods: Avoid statefull High Level Services                                               |
| 2000050     | webMethods: Avoid debug code in Production                                                    |
| 2000104     | webMethods: Avoid calling cached services from Invoke                                         |
| 2000118     | webMethods: Avoid abusive auditing levels on Services                                         |
| 2000120     | webMethods: Avoid calling appendToXXXList                                                     |
| 2000162     | webMethods: Use lexical expressions for trigger filters                                       |
| 2000164     | webMethods: Clear pipeline for audited services                                               |
| 2000168     | webMethods: Use volatile documents for request/replies made through the Broker                |
| 2000178     | webMethods: Don't use too many lexical expressions in trigger filters                         |
| 2000190     | webMethods: Avoid validating service inputs/outputs.                                          |
| 2000192     | webMethods: Avoid watt.server.auditStore set to "local"                                       |
| 2000194     | webMethods: Correctly adjust ThreadPool                                                       |
| 2000200     | webMethods: Data transformation service should be called from transformers                    |
| 2000206     | webMethods: Destroy IdataCursor objects after they are used                                   |


| 61014       | Programming Practices - Error and Exception Handling                                          | 
| ------------|:----------------------------------------------------------------------------------------------|
| 2000110     | webMethods: Top level services must use a standard Exception handling                         |
| 2000112     | webMethods: Start and Commit Transaction verification                                         |
| 2000114     | webMethods: Commit and RollbackTransaction verification                                       |


| 61015       | Programming Practices - File Organization Conformity                                          | 
| ------------|:----------------------------------------------------------------------------------------------|
| 2000026     | webMethods: Avoid non authorized Folder Structure                                             |
| 2000188     | webMethods: Structure Convention                                                              |
| 2000216     | webMethods: Avoid Empty Folders                                                               |
| 2000218     | webMethods: Avoid Packages with more than one root Folder                      |


| 61020       | Programming Practices - Modularity and OO Encapsulation Conformity                            | 
| ------------|:----------------------------------------------------------------------------------------------|
| 2000036     | webMethods: Avoid Service without Signature                                                   |


| 61024       | Programming Practices - Structuredness                                                        | 
| ------------|:----------------------------------------------------------------------------------------------|
| 2000108     | webMethods: Limit the use of Set in Pipeline                                                  |


| 66063       | Secure Coding - API Abuse                                                                     | 
| ------------|:----------------------------------------------------------------------------------------------|
| 2000100     | webMethods: Java Services dangerous calls                                                     |
| 2000102     | webMethods: Java Services calls to System.out or printStackTrace                              |


| 66062       | Secure Coding - Input Validation                                                              | 
| ------------|:----------------------------------------------------------------------------------------------|
| 2000038     | webMethods: ACL Services Settings                                                             |


| 61023       | Volume - Number of LOC                                                                        | 
| ------------|:----------------------------------------------------------------------------------------------|
| 2000158     | webMethods: Limit the size of flow services                                                   |

<a name="Limitations"></a>
# 6. Known Limitations and Possible evolutions
  
# 6.1 Limitations
* adapters outside of JDBC and SAP are not taken into account in v4.0.x  
* analysis of adapter SAP connection is broken (see message `INFO   Unknown Adapter Type WmSAP for node MY_APP:Acme_commun_connexion.sap:connNode_cnx_adapter_sap.....`) for v4.0.2 and 4.0.3. WIP to fix this.     
* new features introduced in wM 7.x to 10.x are not detected    
* TBC

# 6.2 Possible evolutions
* More automation : integrate the postprocessing inside the preprocessor, in one unique process.  
* Update in TOOLS/1_PREPROCESSOR/Webmethods.cfg the List of packages to considered wM public packages and that are not analyzed and create entries for 700, 800, 900, 1000 versions of wM.  

<a name="RNs"></a>
# 7. Components Present in the Package
The following list indicates all the elements/components of the technical package.
* configuration folder : This folder contains the definition of the custom metamodel as well as metrics for MAv2.   
* InstallScripts folder : This folder contains the custom Metric Tree and PL/pgSQL functions for the quality rules.  
* MasterFiles folder : This folder will contain the Master File (WIP as of v4.0.2).     
* TOOLS folder : This folder contains the preprocessor and postprocessor executables and configuration files.   

<a name="VersionOfDoc"></a>
# 8. Version of Documentation Used
Version 2.1 of "Extension - Template description page" is used for this document.  

<a name="RNs"></a>
## Release Notes

## Version 1.0.0 Release Notes  
* June 2006
* Initial release    
* Developed and tested on AIP v5.x      

## Version 3.1.0 Release Notes
* December 2011   
* Compatibility with CAST v7.0.x 

## Version 3.2.0 Release Notes
* June 2012
* Migration to CSS (for the custom rules)    
* not packaged, not published    

## Version 3.3.0 Release Notes
* February 2016   
* Migration to 7.3.5 (postprocessor BAT script to create an .uaxdirectory)
* not packaged, not published   

## Version 4.0.2 Release Notes
* July 2020    
* Migration to 8.3.x : packaging with pck files, and numerous fixes in packaging.   
* Documentation in GitHub WiKi (this page)    
* Tests on AIP 8.3.25 with CMS : creation of wm_is_project is manual, QR ID range is at 2000000, .... but end to end analysis is performed.    
* Java services not tested   
  
## Version 4.0.3 Release Notes
* July-October 2020    
* Creation of Master Files.
* Relocation of QR ID range to 1503000-1503999. 
* Documentation of postprocessing (in 2 phases)
* Published on CAST Extend

## Version 4.0.4 Release Notes
* December 2023
* Fix automatic installation in MNGT schema (Assessment model). In previous release, the metric tree was installed in Central only, by a scoped import.     
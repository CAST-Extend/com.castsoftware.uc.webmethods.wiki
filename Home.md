Welcome to the com.castsoftware.uc.webmethods wiki!
>Target audience: This document is to be used in the use of Extension made available by the Community of CAST Users "Progress Extension" by IT professionals experienced in operating CAST AIP platform for Application analysis.

***
>Warning: The Extension described in this document is delivered as-is. This Extension is made available by CAST User Community and governed by Open Source License. Please consider all necessary steps to validate and to test the Extension in your environment before using it in production.

# 1. Description
This extension analyzes **webMethods Integration Server** applications. The extension should be used in the following situation:
The application boundary has webMethods Integration Server source code.

## 1.1 Version

* Version: 3.3.0  (TBC)

## 1.2 Use cases

* Technology: webMethods Integration Server
* Techno type: EAI / BPM
* KD: Yes
* FP count: Yes (some customers use it to compute AFP)
* Sizing: Yes
* Quality: Yes

# 2. Compatibility

## 2.0 Language versions compatibility

| webMethods Version                      | Supported   | Comment                                       |
| --------------------------------------  | ----------- |  -------------------------------------------- |
| webMethods Integration Server 10.x      | TBD         |                                               |
| webMethods Integration Server 9.x       | TBD         |                                               |
| webMethods Integration Server 8.0       | TBD         |                                               |
| webMethods Integration Server 7.1.x     | Yes         |                                               |
| webMethods Integration Server 6.5 SP1   | Yes         |                                               |
| webMethods Integration Server 6.1       | Yes         |                                               |
| webMethods Integration Server 6.0.1     | Yes         | Used to develop the solution, in 2006         |


                                            


## 2.1 CAST AIP Compatibility

This extension is compatible with **some versions of AIP from 7.3.0 to 8.2.7**, and will be also in future versions.
It relies on Universal Importer.
For the exact versions supported, you should align on service packs qualified for [Siebel v5.x](http://doc.castsoftware.com/display/DOCEXT/Siebel+5.0+-+Release+Notes#Siebel5.0-ReleaseNotes-CASTAIPcompatibility) and PeopleSoft 5.x, since Universal Importer is not always operational.

# Supported DBMS servers

This extension is compatible with the following DBMS servers (hosting the Analysis Service):

| CAST AIP release       | CSS2 | Oracle | Microsoft |
| -----------------------|:----:|:------:|:--------: |
| All supported releases |   ![Supported](https://github.com/CAST-Extend/com.castsoftware.uc.peoplesoft.security/blob/master/check.png)  |    ![Supported](https://github.com/CAST-Extend/com.castsoftware.uc.peoplesoft.security/blob/master/check.png)   |    ![Not Supported](https://github.com/CAST-Extend/com.castsoftware.uc.peoplesoft.security/blob/master/error.png)    | 

## 2.2 Other technology compatibility
No additional information available

## 2.3 Recent implementations 

| Date             | CAST version |  Extension version          | Key notes     |
| ---------------- | ------------ |  -------------------------- | ------------- |
| February 2016    | 7.3.5        | 3.1 + custom postprocessor  |  see AGR      |

 
# 3. Prerequisites & Installation

## 3.1 Prerequisites
The following table gives the complete list of technical prerequisites to be met before installing the Extension:

* An installation of any compatible release of CAST AIP (see table above)
 
## 3.2. Installation Instructions
* **Download** the extension from CAST Extension Downloader
* With Server Manager, **Manage Extension** and select the lastest version of "**_Technology Extension for webMethods_**"
* For AIP 8.0.x to 8.2.x, **Edit** Dashboard Service and **Import Assessment Model** (from CENTRAL to MNGT schema)
** This last step is no more required with AIP 8.3+


# 4. How to use

## 4.1 Features and Environment
TBD

## 4.2 Analysis Strategy
This analyzer relies on a preprocessor to analyze webMethods export files (packages).
Then, the .aux files will be delivered through the DMT, and a **Universal Analyzer job** will process the object and links instances.

## 4.3 Extension of Technology Coverage, with UA/UI
In case of UA/UI, the Extension is extending technology coverage for CAST operations. The specifics below indicate how to operate such Extension.

The source code for webMethods IS need to be submitted to preprocessing with the following file extensions:

| Source Type   | Required Extension|  Mandatory/Optional |  Comment                                                   |
| ------------- | ----------------- |  ------------------ | ---------------------------------------------------------- |
| Program Files | *.p               |                     |                                                            |


### Pre-processors for UAs/UIs
Preprocessing of source code has to be launched before source code delivery.

# 5. What results can be expected
Once the analysis/snapshot generation has completed. The following objects and links will be available in the Analysis Service.
In addition, the following Quality Rules and technical sizes will be available is CAST Dashboards 

## 5.1 Outputs
No additional information is available

## 5.2 Object types
* Progress Program


## 5.3 Links
<image>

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

| 66009       | Architecture - Reuse                                                                          | 
| ------------|:----------------------------------------------------------------------------------------------|
| 2400160     | Avoid Too Many Copy Pasted Artifacts (Progress custom params)                                 |

| 61009       | Complexity - Algorithmic and Control Structure Complexity                                     | 
| ------------|:----------------------------------------------------------------------------------------------|
| 2400180     | Progress: Avoid External Procedures with High Cyclomatic Complexity                           |


| 61027       | Dead code (static)                                                                            | 
| ------------|:----------------------------------------------------------------------------------------------|
| 2400320     | Progress: Avoid unreferenced External Procedures                                              |


| 61028       | Documentation - Volume of Comments                                                            | 
| ------------|:----------------------------------------------------------------------------------------------|
| 2400530     | Progress: Avoid undocumented External Procedures                                              |


| 61019       | Efficiency - SQL and Data Handling Performance                                                | 
| ------------|:----------------------------------------------------------------------------------------------|
| 2400560     | Progress: Avoid tables not having at an index                                                 |


| 61022       | Volume - Number of Components                                                                 | 
| ------------|:----------------------------------------------------------------------------------------------|
| 2400860     | Progress: Avoid External procedures with too many internal procedures                         |

| 61023       | Volume - Number of LOC                                                                        | 
| ------------|:----------------------------------------------------------------------------------------------|
| 2400880     | Progress: Avoid large External Procedures - too many Lines of Code                            |



# 6. Known Limitations
TBD

## 6.1 Limitations
* new features introduced in wM 8.x and 9.x are not detected
* TBC

## 6.2 Possible evolutions
TBD

# 7. Components Present in the Package
The following list indicates all the elements/components of the technical package.
* configuration folder : This folder contains the definition of the custom metamodel  
* InstallScripts folder : This folder contains the custom Metric Tree and PL/pgSQL functions for the quality rules

# 8. Version of Documentation Used
Version 2.1 of "Extension - Template description page" is used for this document.  
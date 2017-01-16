The whole project is split across different packages which work as glue code between server & features and packages that contain the actual feature.

This is cause by the following drivers that should support the scenarios below

# Drivers
## Component based architecture
While every JobServer will contain one instance of the JobbrServer, not might not install any RestAPI or WebDashboad component. You should also be able to store your JobInformations and Artefacts into different storage types.

## Independent Component Release Cycle
Components should have their own release cycle and feature set. As an example: A Web-dashboard could be updated more frequent than the core server component.

## SemVer2.0
All configurable components should follow the SemVer2.0 principle. As an example, the Storage Provider is SemVer2.0 compilant if major changes (you need to adjust your code or DB manually) only happen from version 1.x to 2.0.

## Reduce Server Version Dependency
Internal changes to the server shall be isolated and should not have any impact to storage providers / additional components.

## Isolation
Aka. avoid interfaces changes through all packages even if the interface is not relevant for dependent packages.

### Case 1: Optional Features (like Web UI / Rest API) should not trigger new server version
We would like to isolate functional changes to the related packages. Not everyone want's to install the WebAPI to the server, and therefore not everyone understands a new version of the server without any changes improvements / breaking changes.

### Case 2: Change Propagation
.NET Framework always refers to a exact defined version of a compiled assembly. We would like to isolate the changes related only to the storage layer as low as possible. Given that, a change to the Storage Funtionality in MSSQL should not cause a new version of the Raven Storage adapter or Web API.


# Release Cycle
Each Optional / Extended Feature should be able to release packages on their own, but implementing the specification to which the server is compatible to.

# Scenarios
1. Release a new Storage Provider which supports MSSQL2016
This is a non-breaking change

#Approaches
*Same Repository*
If the WebApi would reside in the the same repository as the server lives, they would be coupled also by their version. When WebApi introduces a new feature, also the server gets bumped (because they reside on the same repo)

*Direct Depedency to Server*
Both WebAPi and Server reside in separate repositories, where as the WebAPI references the concrete sever project and therefore also compiles to a specific version of the server. 


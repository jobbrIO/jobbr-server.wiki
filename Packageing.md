The whole project is split across different packages which work as glue code between features

This is cause by the following drivers

# Optional Features (like Web UI / Rest API) should not trigger new server version
We would like to isolate functional changes to the related packages. Not everyone want's to install the WebAPI or RestAPI to the server, and therefore not everyone understands a new version a the server if only an optional feature has improvements / breaking changes.

# Change Propagation
.NET Framework always refers to a exact defined version of a compiled assembly.